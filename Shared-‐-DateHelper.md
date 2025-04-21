# Overview

The `DateHelper` class, located in the `ModularNet.Shared.Helpers` namespace, is a `static` utility class providing common helper methods for date and time manipulations. Being static, its methods can be called directly (e.g., `DateHelper.SomeMethod()`) without needing to create an instance of the class.

As part of the **Shared** layer, these utilities are intended to be reusable across different parts of the application, such as the Business Logic and Infrastructure layers.

# Methods

### `static DateTime UnixTimeStampToDateTime(double unixTimeStamp)`

* **Purpose:** Converts a Unix timestamp value into a .NET `DateTime` object.
* **Input:** A `double` representing the number of seconds that have elapsed since the Unix epoch (January 1st, 1970, at 00:00:00 Coordinated Universal Time - UTC).
* **Mechanism:**
    1. Creates a `DateTime` object representing the Unix epoch (1970-01-01 00:00:00) explicitly set to `DateTimeKind.Utc`.
    2. Adds the input `unixTimeStamp` (as seconds) to this epoch `DateTime`.
    3. Returns the resulting `DateTime` object, which will also have `DateTimeKind.Utc`.

### `static int DifferenceBetweenTwoDatesInDays(DateTime firstDate, DateTime secondDate)`

* **Purpose:** Calculates the whole number of days between two given dates, ignoring the time-of-day components.
* **Input:** Two `DateTime` objects, `firstDate` and `secondDate`.
* **Mechanism:**
    1. Takes only the Date part of each input `DateTime` (effectively setting the time to 00:00:00).
    2. Subtracts the `secondDate.Date` from the `firstDate.Date` to get a `TimeSpan`.
    3. Returns the `TotalDays` property of the resulting `TimeSpan`, cast to an `int`.
    * *(Note: The result is positive if `firstDate` is later than `secondDate`, negative if earlier, and zero if they are the same day).*

### `static int SecondsUntilMidnight()`

* **Purpose:** Calculates the number of seconds remaining from the current moment (in UTC) until the next midnight (00:00:00 UTC).
* **Mechanism:**
    1. Gets the current time using `DateTime.UtcNow`.
    2. Determines the date part of the current UTC time.
    3. Calculates the `DateTime` representing the *next* midnight UTC by adding one day to the current date part.
    4. Finds the `TimeSpan` difference between the next midnight and the current UTC time.
    5. Returns the `TotalSeconds` property of that `TimeSpan`, cast to an `int`.

### `static string GetMonthName(int monthNumber)`

* **Purpose:** Retrieves the abbreviated name of a month based on its number (1 for January, 12 for December).
* **Input:** An `int` representing the month number (1-12).
* **Mechanism:**
    1. Accesses the date/time formatting information associated with the **current thread's culture** using `System.Globalization.DateTimeFormatInfo.CurrentInfo`.
    2. Calls the `GetAbbreviatedMonthName` method on this format info object, passing the `monthNumber`.
    3. Returns the resulting abbreviated month name string.
    * *(Note: The output of this method is culture-dependent. For example, in an "en-US" or "en-GB" culture, month 1 returns "Jan", while in an "es-ES" culture, it would return "ene").*

## Usage

These static methods can be called from any project within the solution that references the `ModularNet.Shared` project, providing consistent date/time utility functions.