# module-1-packet-detective
learning how the cloud works... i know it's very broad
## What I saw on the Rhombus Console login page
- GET, 200, Type: document
- Remote Address: IPv6, in Amazon CloudFront's range (2600:9000::), port 443
- Lesson: the page comes through a CDN with rotating, shared IPs,
  which is why vendors give domain allowlists instead of IPs
