SATOSHI RUSH — Vercel deployment

1. Extract this ZIP file.
2. Open https://vercel.com/ and sign in.
3. Choose Add New... > Project.
4. Import a Git repository containing these files, OR use Vercel's supported CLI deployment:
   - Install Node.js
   - Run: npm install -g vercel
   - Open a terminal in this folder
   - Run: vercel
   - Follow the prompts; choose the default static deployment settings.
5. When deployment finishes, Vercel gives you a public URL.

The page is configured with the public BTC receiving address supplied by the site owner.
It reads confirmed received totals and recent transactions from the public Blockstream API.
It refreshes approximately every 60 seconds.

Security:
- Never add a seed phrase, private key, wallet password, or recovery phrase to this site.
- Confirm the receiving address from your own wallet before publishing.
- The current site is a donation information page, not a custody service or investment.
- Public blockchain data is not proof of a person's identity.
