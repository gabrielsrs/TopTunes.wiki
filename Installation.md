## Steps
Follow these steps to set up and run the application locally:

1. Clone the Repository

```git
git clone https://github.com/gabrielsrs/TopTunes.git
```

2. Navigate to the Project Directory
```bash
cd repo-path
```

3. Install Dependencies
```bash
npm install
```

4. Set Up Environment Variables
```env
PORT=3000
CLIENT_ID=your-client-id
CLIENT_SECRET=your-client-secret
```

5. Start the Application
- Use when have nodemon Installed
```bash
npm run dev
```
- Use to run on node
```bash
npm run dev-node
```
## Dependencies
- Packages and versions 
```txt
    "axios": "^1.7.2",
    "dotenv": "^16.4.5",
    "ejs": "^3.1.10",
    "express": "^4.19.2",
    "socket.io": "^4.7.5"
```