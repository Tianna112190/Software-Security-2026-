# CS 305 Software Security: Artemis Financial

**Author:** Tatianna Fulton  
**Artifact:** Practices for Secure Software Report (Project Two)

## The Client

Artemis Financial is a company that makes financial plans for its customers. It wanted to protect customer data in its web application. It asked for a checksum to verify data and for secure communication over HTTPS.

## What I Did Well

I found problems both by reading the code and by using a scanning tool. My manual review caught a hard-coded "root" database password and endpoints with no login. Secure code matters because one weak spot can expose customers' financial data. For a company like Artemis, that could mean lost customers, lawsuits, and fines.

## What Was Challenging or Helpful

Setting up the dependency-check tool was the hardest part, since it needed a newer version and an NVD API key. The vulnerability assessment flow diagram was the most helpful, because it showed me what to check and in what order.

## Adding Layers of Security

I added a SHA-256 checksum, switched the app to HTTPS with a self-signed certificate, ran a dependency check, and reviewed the code by hand. In the future, I would use the same flow diagram, the dependency-check tool, and the National Vulnerability Database to decide what to fix first.

## Checking That the Code Works and Is Secure

I ran the app and confirmed it worked over HTTPS with no errors. I checked my checksum against one made separately, and they matched. Then I ran the dependency check again. My code only used Java's built-in tools, so it didn't add any new vulnerabilities.

## Tools and Practices I Will Use Again

- OWASP Dependency-Check
- The National Vulnerability Database
- Java Keytool
- Not hard-coding passwords, using approved algorithms, and handling errors safely

## What I Would Show Employers

I would show my Practices for Secure Software Report. It shows that I can find security problems, fix them in code, test the fixes, and explain my choices clearly.
