# HTTPS File Server Script


This project provides a simple Python script (`serve_https.py`) to serve files in the current directory over an HTTPS endpoint using a self-signed SSL certificate.
The script automatically generates a self-signed certificate using the Python `cryptography` library—no OpenSSL required.

## Features
- Serves files in the current directory over HTTPS
- Automatically generates a self-signed SSL certificate if not present
- Uses Python's built-in HTTP server and SSL modules
- Uses the Python `cryptography` library for certificate generation (no OpenSSL dependency)

## How It Works

```mermaid
graph TD
   A(Start Script) --> B{{Check for selfsigned.crt and selfsigned.key}}
   B -- Exists --> C[Start HTTPS Server]
   B -- Not Exists --> D["Generate Self-Signed Certificate (cryptography)"]
   D --> C
   C --> E[Serve Files on https:\//localhost:4443/]
```

## Usage

1. **Requirements:**
   - Python 3.6+
   - The `cryptography` library (install with `pip install cryptography`)

2. **Install dependencies:**
   - Install the required package:
     ```sh
     pip install cryptography
     ```

3. **Run the script:**
   ```sh
   python serve_https.py
   ```
   - Optionally, specify a port:
     ```sh
     python serve_https.py 8443
     ```

4. **Access the server:**
   - Open your browser and go to: https://localhost:4443/
   - You may see a warning about the self-signed certificate. Proceed to continue.

## Certificate Details
- The script generates `selfsigned.crt` and `selfsigned.key` in the current directory if they do not exist.
- The certificate is valid for 365 days and uses `localhost` as the common name (CN).
- Certificate and key are generated using the Python `cryptography` library (no OpenSSL required).

## Security Note
- This server is intended for local development and testing only. Do not use self-signed certificates in production environments.

## License
MIT
