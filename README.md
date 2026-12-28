# Android Versions App

A simple Android application that displays Android releases in a
scrollable list.

## Features

-   Displays 12 Android versions with their code names, version numbers,
    and logos.
-   Uses `RecyclerView` with `LinearLayoutManager` for a vertical list.
-   Uses `CardView` and `ConstraintLayout` to design each list item.
-   Alternates row background colors for easier reading.
-   Shows a `Toast` message when a version is selected.
-   Shuffles the list when the app starts.
-   Includes a **Sort A-Z** button to sort versions alphabetically by
    code name.
-   Supports light and dark themes.

## Technologies

-   Android Studio
-   Java
-   XML
-   AndroidX RecyclerView
-   AndroidX CardView
-   ConstraintLayout

## Project Structure

-   `MainActivity.java` --- initializes the version list and handles
    sorting.
-   `AndroidVersion.java` --- data model for an Android version.
-   `AndroidVersionAdapter.java` --- binds version data to RecyclerView
    items.
-   `activity_main.xml` --- main screen layout.
-   `item_android_version.xml` --- layout for each version card.
-   `res/drawable/` --- Android version logo images.
