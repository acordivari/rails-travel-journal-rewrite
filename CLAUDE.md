# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Layout

The Rails app lives in **`vagabond_app/`** — run all commands from there, not the repo root. The root `README.md` is a mirror of `vagabond_app/README.md`; keep both in sync when editing.

## Versions & prerequisites

- Ruby **3.3.0** (pinned in `vagabond_app/.ruby-version` — any version manager honoring that file works), Rails **~> 8.0.5**, Bundler 4.
- Requires a running **PostgreSQL** server (schema uses the `citext` extension) and **ImageMagick** for Active Storage variants.

## Commands (from `vagabond_app/`)

```bash
bundle install
bin/rails db:create db:migrate db:seed   # seeds 50 cities; SKIP_CITY_IMAGES=1 skips ~50 image lookups
bin/dev                                  # Rails server + Tailwind watcher (Procfile.dev)
bundle exec rspec                        # full suite
bundle exec rspec spec/models/post_spec.rb:12   # single file / example
bundle exec rubocop                      # style (rubocop-rails-omakase)
bundle exec brakeman                     # security scan
bin/rails cities:backfill_images         # attach stock images to cities missing one (FORCE=1 re-fetches all)
```

If running plain `bin/rails server` instead of `bin/dev`, build CSS once with `bin/rails tailwindcss:build`.

Demo logins from seeds: `alex@example.com` (admin), `mai@example.com`, `sam@example.com` — all password `password`.

## Modernization status

This is a **ground-up rewrite** of the original Rails 5.0 / Ruby 2.3 app (andrewdc92/Vagabond). The rewrite landed in commit `a145050` ("Rebuild on modern Rails 8 / Ruby 3.3 stack"); everything before that in git history is the legacy app (Sprockets/CoffeeScript/jQuery/Bootstrap, committed secrets.yml) — useful only for archaeology, not as a pattern source. No legacy code remains in the working tree. New work should follow the current stack:

- Hotwire (Turbo + Stimulus) over **importmap** — no Node/bundler; Propshaft + Tailwind CSS v4
- Active Storage for all images (city cover, post photo, user avatar)
- Rails 8 Solid stack (solid_queue/cache/cable) available; RSpec + FactoryBot (not Minitest/fixtures)

## Architecture

Server-rendered MVC monolith. Domain is four models:

```
User ──< Post >── City
 │        │
 │        └──< Comment
 └──────────────┘
```

- DB enforces integrity (NOT NULL FKs, citext unique emails); `dependent: :destroy` throughout.
- **Auth/authorization** is session-based (`has_secure_password`) and centralized in `app/controllers/concerns/authentication.rb`: `current_user`, `require_login`, `require_admin`, and `authorize_owner_or_admin(owner)` used as `before_action` guards. Roles: guest (browse), member (own posts/comments), admin (`user.admin?` — manage cities, delete anything). Enforce authorization in controllers, not just by hiding view links.
- **Routing**: RESTful with shallow nesting `cities → posts → comments`; root is a dedicated landing page (`HomeController#index`), distinct from `/cities`. A catch-all 404 route must stay last in `config/routes.rb`.
- **Comments** create/destroy via Turbo Streams (`app/views/comments/*.turbo_stream.erb`), no full page reload.
- **City stock images**: creating a city without an upload enqueues `AttachCityImageJob`, which calls the keyless `CityImageLookup` service (`app/services/city_image_lookup.rb`): Wikipedia page summary → Openverse → deterministic Picsum fallback, rejecting flags/seals/SVGs and non-image downloads. `City#attach_stock_image!(force:)` is the model entry point.
- Pattern conventions: thin controllers; validations/scopes/small domain methods on models; anything else goes in `app/services/` or a job. Shared view chrome in `app/views/shared/`; Stimulus controllers in `app/javascript/controllers/`; reusable Tailwind component classes in `app/assets/tailwind/application.css`.

## Tests

- `spec/factories.rb` (single file) with FactoryBot + Faker; request specs log in via `spec/support/auth_helpers.rb`.
- Suite covers models, request specs per controller, and the `CityImageLookup` service (HTTP stubbed).
