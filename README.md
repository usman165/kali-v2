# Kali Basics – Network Vault

An interactive, offline-ready Kali Linux and Docker learning vault with gamified terminal missions, an in-browser Linux sandbox, and real-time community features.

## Run with Docker

Build the image and start the container on port `8080`:

```bash
docker build -t kali-vault .
docker run -p 8080:80 kali-vault
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.
