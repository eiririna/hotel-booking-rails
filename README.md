# Hotel Booking — Ruby on Rails

A web application for a small hotel. Guests browse rooms, book stays and leave reviews. Administrators manage rooms and reservations, and moderate reviews.

## Features

**For guests**
- Sign up and sign in (Devise)
- Browse rooms with descriptions and prices (money-rails)
- Book a room for check-in and check-out dates
- Leave a review with a rating. It appears after an administrator publishes it

**For administrators** (`/admin`, access checked with Pundit policies)
- Create, edit and delete rooms
- View, confirm and edit reservations, and export them to CSV
- Publish or delete reviews
- Sidekiq dashboard at `/sidekiq`

**JSON API**
- `GET /api/users/:id`: a user's details
- `GET /api/users_by_email?email=…`: find a user by email

## Tech stack

Ruby 3.1 · Rails 7.0 · PostgreSQL · Devise · Pundit · money-rails · Sidekiq · Turbo · Tailwind CSS · RSpec

## Getting started

```bash
bundle install
yarn install
bin/rails db:setup
bin/dev            # Rails server, JS and CSS watchers (Procfile.dev)
```

Then open http://localhost:3000.

## Tests

```bash
bundle exec rspec
```

Model specs cover rooms, reservations, reviews and users. Request specs cover the pages and the API.
