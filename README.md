# Twitch Emote Counter

A C# command-line utility that fetches a user's Twitch chat logs from [a third-party chat log API](https://logs.ivr.fi/) and ranks a user's emote usage.

## Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) (`.NET 10`)

## Setup
1. Open `src/emotes.txt` and list the emotes you want to track, separated by **spaces**.
2. Build the solution with `dotnet build`.

## Usage
Run the CLI by typing `dotnet run --project src -- <channel> <username> <year> <month>`.

| args | description |
|:---:|:---:|
|`channel`|Twitch Channel Name|
|`username`|Twitch User to scan|
|`year`|Starting year to scan|
|`month`|Starting month to scan|

## Notes
- The log API enforces rate limits. If too many requests are made in a short period, some monthly logs may not be fetched (`HTTP 429 Too Many Requests`).
