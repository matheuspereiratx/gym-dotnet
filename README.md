# Gym check-in (Windows .NET)

Lets members check in at the turnstile with their face. I put this together in C# for Windows .NET.

Member looks at the camera, turnstile gets a result in about a second.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

Keep the engine files next to the built executable, or the service can't find them.

Thanks for reading. Pull requests with small fixes are fine.
