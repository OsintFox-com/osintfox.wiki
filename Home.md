🦊 OSINTFox Project Wiki

### Project Objective

OSINTFox is an advanced Open-Source Intelligence (OSINT) tool designed to rapidly search, collect, analyze, and aggregate publicly available intelligence on digital entities such as:
• Emails
• Domains
• IP addresses
• Usernames
• Phone numbers
• Passwords and Hashes
• Keywords

The tool integrates multiple premium external OSINT APIs into a single interface, streamlining digital investigations for researchers, security analysts, penetration testers, and law enforcement.

***

### Technology Stack
• Runtime: Cloudflare Workers / Node.js (Express.js as alternative)
• Language: JavaScript (ES Modules)
• Containerization: Docker (Optional)
• Utilities: safeFetch.js (Robust HTTP requests with automatic retries)

***

### Project Structure

```bash
osintfox-api/
├── utils/
│ └── safeFetch.js # Robust fetch with retry mechanism
├── services/
│ ├── shodan.js # Shodan API integration
│ ├── whoisxml.js # WhoisXML API integration
│ ├── hunter.js # Hunter.io API integration
│ ├── leakcheck.js # LeakCheck.io API integration
│ ├── osintIndustries.js # OSINT Industries integration
│ └── lampyre.js # Lampyre API integration (task-based)
├── server.js # Express server (Node.js alternative)
└── worker.js # Cloudflare Worker script
```

3. **Run the Server:**

```bash
npm start
```
⸻

🌐 **API Usage**

Base URL:

```Endpoint
https://your-worker-domain/api/search?type={TYPE}&query={QUERY}
```

**Search Types Supported:**

• ip
• domain
• email
• username
• phone
• keyword
• hash
• password

### Example Requests:

**IP Search**

```URL
/api/search?type=ip&query=8.8.8.8
```

**Email Search**

```URL
/api/search?type=email&query=example@gmail.com
```
**Domain Search**

```URL
/api/search?type=domain&query=openai.com
```
⸻

🔍 **Handling Responses**

Each response returns an aggregated JSON structure with individual results per integrated service.

Successful Response Example:

```json
{
"success": true,
"results": {
"shodanHostInfo": { ... },
"ipGeolocation": { ... },
"reverseIP": { ... },
"lampyre": { ... }
}
}
```


Error Handling:
• Each individual service returns clear error messages if it fails.

```json
{
"success": true,
"results": {
"shodanHostInfo": { "error": "IP not found" },
"lampyre": { "error": "Task timeout" }
}
}
```
***

### Common Errors & Troubleshooting

Error Message Description Solution
HTTP error! status: 404 IP or entity not found in the respective service Normal behavior, handle gracefully
Unexpected token 'd', data:{"mod"... is not valid JSON Improper streaming usage of OSINT Industries Use non-stream mode (useStream=false)
fetchWithRetry not defined Import issue (safeFetch.js) Correct the import statement to import { safeFetch }

***

### Best Practices
* Use Promise.allSettled() for parallel execution.
* Clearly handle and return service-specific errors.
* Validate query parameters strictly.
* Document clearly anyd

***

> Future Features
> Integration of AI-based analytics (GPT-4 API)
> OSINTAG integration: Open Standard Entity Tagging System
> Advanced data visualization capabilities
> User accounts and API usage monitoring

***

🚨 Legal Disclaimer

OSINTFox is intended for legitimate security research, OSINT investigations, and educational purposes only. Always ensure compliance with local laws, GDPR, and applicable privacy regulations.

***


© 2025 OSINTFox. All rights reserved.
