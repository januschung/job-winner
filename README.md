# Job Winner

<p align="center">
  <img alt="Adding an application, filtering by status, adding an interview, checking upcoming interviews, then switching to dark mode" src="readme-img/hero.gif" width="800">
</p>

## Live Demo

🚀 Check out the live demo! 👉 https://jobwinner.duckdns.org

✨ The data refreshes automatically every hour, so feel free to explore and test out any feature!

Let me know if you'd like any further tweaks by submitting an issue!

## Background

I lost my job right before the holiday season in 2022. I need to look for a new job and apply for as many as I can while all the big techs are laying off talents.

To keep track of job applications:

1. Use Google Spreadsheet (I am using it before this project). It is ugly, hard to maintain and easy to mess up the layout.
1. Use online tool like huntr.co. But it can only track 40 jobs and I don't want to spend a dime for the premium service.
1. Use pen and paper. It works but I can't copy and paste information such as the job url link and utilize it later.

None of the about is fun or totally fit my use case.

That's the reason for me to build something for myself, and potentially you, to get the job done (and to get a new job successfully!)

## Benefit of Job Winner

Job Winner helps you keep track of all your job applications in one place—totally free! No hidden fees, and you won't have to worry about your personal data being sold.

One of the handy features is the Profile Page. This is where you can store all the personal information that job applications often ask for (like your LinkedIn URL). Plus, it has a super handy feature that lets you copy any field to your clipboard with just a click.

## Features

Screenshots below follow your GitHub theme (light or dark). Media matches the [UI repo](https://github.com/januschung/job-winner-ui).

1. **Board:**

   All your applications in one place, most actionable first. Filter by status with the chips, or search by company, job title or description (press `/` to jump to search). Light and dark mode.

   <img alt="The board in light and dark mode" src="readme-img/board-split.webp" width="900">

1. **Add, edit and delete applications:**

   Track the company, title, salary range, applied date, status, job link and notes.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="readme-img/application-dark.webp">
     <img alt="Editing an application" src="readme-img/application-light.webp" width="720">
   </picture>

1. **Interviews:**

   Each application keeps its interviews: date, interviewer, status and notes. Changes save automatically.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="readme-img/interviews-dark.webp">
     <img alt="The interviews of an application" src="readme-img/interviews-light.webp" width="720">
   </picture>

1. **Offer:**

   Record an offer's date, salary and details against the application.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="readme-img/offer-dark.webp">
     <img alt="An offer on an application" src="readme-img/offer-light.webp" width="720">
   </picture>

1. **Interview list and offer list:**

   Upcoming interviews and all offers across applications, with sortable columns. The header badges show how many of each you have.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="readme-img/interview-list-dark.webp">
     <img alt="Upcoming interviews across applications" src="readme-img/interview-list-light.webp" width="720">
   </picture>

1. **Profile:**

   Store the personal details applications keep asking for (address, phone, LinkedIn and more) and copy any field with one click.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="readme-img/profile-dark.webp">
     <img alt="The profile, with a copy button on every field" src="readme-img/profile-light.webp" width="720">
   </picture>

1. **Bookmarks and Q&A:**

   Keep your favourite job boards a click away, and your answers to common interview questions ready to reuse.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="readme-img/collections-dark.webp">
     <img alt="Bookmarks and Q&A" src="readme-img/collections-light.webp" width="720">
   </picture>

1. **Mobile, and in Spanish:**

   Works on phones, and the whole app is available in English and Spanish.

   <img alt="The board, menu and an application on phones, in light and dark mode" src="readme-img/mobile-split.webp" width="900">

## Components

Job Winner has two components:

1. Backend (this repo)
1. [UI](https://github.com/januschung/job-winner-ui)

## About this repo

This is the backend for Job Winner. The stack:

1. Java 17
1. Spring Boot 4.2.1
1. Spring WebFlux
1. GraphQL
1. PostgreSQL (Flyway migrations; optional H2 for local use)

The API is GraphQL at `POST /graphql`. With the default profile, GraphiQL is at `/graphiql`.

## Build and Run the App with Docker Compose

You have two options for data persistence:

* **PostgreSQL**, a SQL database instance suitable for production releases
* **H2**, a much simpler file-backed store that is useful for local testing

### PostgreSQL

1. Build the App with docker compose

```console
docker compose up builder
```

2. Run the App with docker compose. This will initialize the database automatically.

```console
docker compose up -d
```

3. Administer the database:

    * Visit http://localhost:8081/. Information can be found or modified in [application.properties](src/main/resources/application.properties).
        * System: `PostgreSQL`
        * Server: `db`
        * User: `postgres`
        * Password: `example`
        * Database: `postgres`

Please follow the build instructions from the [UI repo](https://github.com/januschung/job-winner-ui) to bring up the UI.

### H2

1. Build the App with docker compose

```console
docker compose up builder
```

2. Initialize the H2 database and run the app (**do this the first time you run it**)

```console
SPRING_SQL_INIT_MODE=always docker compose up app-h2
```

3. Subsequent runs can skip the initialization:

```console
docker compose up app-h2
```

Please follow the build instructions from the [UI repo](https://github.com/januschung/job-winner-ui) to bring up the UI.

## Contributing

We welcome contributions! If you'd like to help improve Job Winner, here's how you can contribute:

1. Fork the repository.
1. Create a new branch for your feature or fix.
1. Make your changes and ensure the tests are passing.
1. Submit a pull request with a description of the changes you've made.

Feel free to open an issue if you have any questions or suggestions!