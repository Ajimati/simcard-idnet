# SIM activation check (ID reader .NET, C#)

Verifies the buyer during SIM activation. Written in C#, targeting ID reader .NET.

The customer takes a selfie that is matched to the ID scan before the number goes live.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Full pipeline

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Rough edges are mine; let me know and I'll patch them.
