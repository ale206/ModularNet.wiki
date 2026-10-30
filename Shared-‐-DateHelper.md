# `DateHelper` (`ModularNet.Shared.Helpers`)

Static utility class providing date and time helper methods across layers.

## Methods

- **`DateTime UnixTimeStampToDateTime(double unixTimeStamp)`**: Converts a Unix timestamp (seconds since 1970-01-01T00:00:00Z) into a UTC `DateTime`.
- **`int DifferenceBetweenTwoDatesInDays(DateTime firstDate, DateTime secondDate)`**: Returns the whole number of days between `firstDate.Date` and `secondDate.Date`.
- **`int SecondsUntilMidnight()`**: Returns the number of seconds remaining from `DateTime.UtcNow` until the next UTC midnight.
- **`string GetMonthName(int monthNumber)`**: Returns the culture-dependent abbreviated month name for `monthNumber` (1–12) via `DateTimeFormatInfo.CurrentInfo`.
