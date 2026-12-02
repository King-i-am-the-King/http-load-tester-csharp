# Networking101: HTTP POST Load & Socket Tester

A lightweight C# console utility built to demonstrate raw TCP socket connections, custom HTTP/1.1 `POST` request construction, and basic server load testing. 

## ⚠️ Legal Disclaimer & Acceptable Use

**For Educational and Authorized Testing Purposes Only.**

This software is provided strictly for educational research, academic study, and authorized network stress-testing. 
* **Authorization Required:** Only run this tool against local test environments (`127.0.0.1`), virtual labs, or servers for which you have obtained explicit, prior written permission from the owner.
* **No Liability:** The author(s) assume no liability and are not responsible for any misuse, service disruption, or damage caused by this program.
* **Compliance:** End users are solely responsible for complying with all applicable local and international laws.

---

## 🛠️ How It Works

This tool uses .NET's `TcpClient` and `NetworkStream` classes to establish direct TCP connections over port `80` and transmit raw HTTP/1.1 `POST` requests with randomized payloads:
* **Cryptographic Payload Generation:** Uses `RandomNumberGenerator` to generate an alphanumeric payload matching your specified size in kilobytes.
* **Dynamic Routing:** Appends a randomized endpoint path (`/data-1` through `/data-999`) to simulate varied incoming request routes.
* **Configurable Pacing:** Controls test duration in seconds and request intervals in milliseconds.

---

## 🚀 Getting Started

### Prerequisites
* [.NET 6.0 SDK or newer](https://microsoft.com)

### Running the Tool
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd http-load-tester-csharp
   ```
2. Run the application:
   ```bash
   dotnet run
   ```
3. Follow the interactive prompts using a safe local target (such as `127.0.0.1`):
   ```text
   packet duraton seconds
   10
   Packet delay milleseconds
   500
   Type a valid ipv4
   127.0.0.1
   Type a valid packet size in kb
   4
   ```

---

## 📄 License

This project is licensed under the MIT License—see the `LICENSE` file for details.
