# Salsa Practice Coach 💃🕺

A Ruby on Rails application that helps salsa dancers turn practice reflections into actionable improvement plans.

Built for RubyConf 2026's **Ruby for Funsies** scholar project track.

## Philosophy

This project was inspired by a lesson I've learned from both Ruby and salsa dancing:

> Master the basics before chasing complexity.

New dancers often focus on flashy combinations and advanced patterns.

Experienced dancers know that timing, connection, and strong fundamentals matter far more.

Ruby feels similar in many ways!

While it's easy to get excited about clever abstractions and advanced language features, the most beautiful Ruby is often the simplest:

- Clear names
- Small methods
- Simple objects
- Following conventions
- Code that reads like the domain

This project explores that idea through a hobby I love.

## The Problem

After a salsa class or practice session, dancers often leave with feedback like:

- "Work on your timing."
- "Keep your frame stronger."
- "Improve your connection."

The challenge isn't getting feedback.

The challenge is knowing what to practice next.

## The Solution

The dancer enters:

- What went well
- What didn't go well
- Instructor feedback
- Personal observations

The app generates:

- A focus area
- A short explanation
- A recommended drill
- A practice combination
- A recommended salsa song

Example:

**Input**

> Lost the beat during turns.
> My instructor told me to improve timing and hear the count.

**Output**

Focus Area: Timing

Drill:
Practice the basic step while counting:
1 2 3
5 6 7

Combination:
Basic Step → Cross Body Lead → Inside Turn

Song:
Marc Anthony — Valió la Pena

## Architecture

### Domain Models

- PracticeReflection
- FocusArea
- Song
- PracticePlan
- MoveCombination

### Service Objects

- ReflectionAnalyzer
- PracticePlanGenerator
- MoveRecommendationEngine
- SongRecommendationEngine

## Tech Stack

- Ruby 3.4+
- Rails 8
- SQLite
- Hotwire
- Turbo
- Tailwind CSS
- Minitest
- RuboCop
- Brakeman

## Running Locally

```bash
bundle install
bin/rails db:create db:migrate db:seed
bin/dev
```

Visit:

```text
http://localhost:3000
```

## Running Tests

```bash
bin/rails test
```

```bash
bin/rubocop
```

```bash
bin/brakeman
```

## RubyConf 2026

### From Ruby Objects to Salsa Moves

This project explores how Ruby can enhance a hobby while demonstrating a simple idea:

> Beautiful Ruby and beautiful salsa aren't about complexity.
>
> They're about mastering the fundamentals so well that everything else feels effortless.

## License

MIT
