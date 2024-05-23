Welcome to the serverless wiki!


# Serverless architecture Design
- event-driven: Each function only runs when it is triggered by a certain event, and it does not run otherwise.
- Edge computing: Serverless functions can be run from anywhere on any machine, as long as they are still in communication with the rest of the application, which makes it possible to incorporate [edge computing](https://www.cloudflare.com/learning/serverless/glossary/what-is-edge-computing/) into the application's architecture by [running code at the network's edge](https://blog.cloudflare.com/introducing-cloudflare-workers/?_gl=1*kes3a7*_ga*NDk4ODc4MTU3LjE3MTYzODgwNTk.*_ga_SQCRB0TXZW*MTcxNjQyMzIyMC4yLjAuMTcxNjQyMzIyMC4wLjAuMA..).
- In serverless computing, the application automatically scales up as usage increases. The cloud vendor's infrastructure starts up ephemeral instances of each function as necessary. 
