# Movieland

Movieland is an Android movie-discovery app. It retrieves movie catalogs from a remote API, organizes titles into discovery categories, shows detailed movie information, and lets users maintain a local personal list.

## Purpose

The app turns movie browsing into a simple discovery loop: discover a title, inspect its details, and save it for later. It demonstrates paginated API consumption, MVVM-style presentation, repository boundaries, DTO mapping, and local persistence with Room.

## User flow

```text
Open app
  -> home loads movie categories
  -> browse now playing, popular, top rated, or upcoming
  -> scroll through paginated results
  -> open a movie detail screen
  -> read metadata and description
  -> add or remove the title from My List
  -> return later to the local My List
```

## Features

- Now-playing movie catalog
- Popular movie catalog
- Top-rated movie catalog
- Upcoming movie catalog
- Paginated catalog loading
- Movie detail screen
- Local My List/watchlist
- Loading, empty, and error UI states
- Android navigation between home, detail, view-all, and personal-list screens

## Architecture

```text
Activity / Fragment
  -> ViewModel
  -> Repository
  -> remote API or local Room data source
  -> mapper
  -> application model
  -> adapter and XML layout
```

Source organization:

- `presentation/`: screens, ViewModels, and RecyclerView adapters
- `data/datasource/`: remote and local feature data sources
- `data/repository/`: repository implementations
- `data/paging/`: Paging sources for movie categories
- `data/source/network/`: API service and response DTOs
- `data/source/local/`: Room database, DAO, and entities
- `data/mapper/`: DTO/entity to application-model conversion
- `di/`: dependency-injection setup
- `utils/`: result handling and shared UI utilities

## Data flow

### Catalog browsing

```text
HomeViewModel
  -> MovieRepository
  -> category PagingSource
  -> MovielandApiService
  -> response DTO
  -> MovieMapper
  -> PagingData<Movie>
  -> MovieAdapter
```

### My List

```text
Detail screen
  -> MyListViewModel
  -> MyListRepository
  -> MyListDataSource
  -> Room DAO
  -> MyListEntity
  -> MyListMapper
  -> My List screen
```

This keeps network DTOs, database entities, and UI/domain models separate so changes in one layer do not leak through the whole application.

## Technology stack

- Kotlin
- Android SDK
- Gradle Kotlin DSL
- Android Fragments and XML layouts
- ViewModels and repository pattern
- Paging source for catalog pagination
- Room for local My List persistence
- Retrofit-style API service layer

## Setup

1. Open the project in Android Studio.
2. Check `app/build.gradle.kts` for the required SDK and dependency versions.
3. Configure the movie API base URL and API credential in the project’s expected local configuration.
4. Sync Gradle.
5. Run the `app` configuration on an emulator or device.

Build from the command line:

```bash
./gradlew assembleDebug
```

Run tests:

```bash
./gradlew test
./gradlew connectedAndroidTest
```

## API and security

Do not commit a production API key. Use a local properties/environment mechanism and document the required variable names without publishing their values. Add request caching, retry policy, and graceful rate-limit handling before production release.

## Limitations and next steps

- Add automated ViewModel, repository, and UI tests.
- Add offline catalog caching and retry states.
- Add search, trailers, ratings, and share actions.
- Add accessibility review and localization.
- Add an explicit API-key setup example.

## License

No license is currently declared. Add a license before external redistribution.
