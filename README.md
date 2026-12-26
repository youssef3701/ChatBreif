# ChatBrief: put it online

Files: `index.html` (the website) and `api/brief.js` (the AI connection).

1. **AI key.** Sign up at https://console.anthropic.com. Buy a small amount of credit, keep auto-reload OFF, then create an API key. The credit is your spending cap. Never share the key or put it in a file.
2. **GitHub.** Make a free account, create a new repository, choose "uploading an existing file", and drag in `index.html` and the `api` folder. Check that the file shows as `api/brief.js`.
3. **Vercel.** Sign in at https://vercel.com with GitHub. Add New > Project > import your repository.
4. **Key.** Before pressing Deploy, open Environment Variables. Name: `ANTHROPIC_API_KEY`. Value: your key.
5. **Deploy.** Open your new address, paste a test chat and press "Make the brief".

If it fails: open the project's Logs in Vercel. If you added or changed the key after deploying, redeploy.

Note: Vercel's free Hobby plan is for personal or non-commercial use only. Move to a paid plan before using this as a business.
