Business Problem
A development team of 5 engineers is pushing code directly to main, breaking production weekly. There are no automated tests, no code reviews, and no validation before deployment. You are hired as the DevOps engineer to fix this.

Your Solution
Design and implement a fully automated CI pipeline that:

• Enforces GitFlow — nobody pushes to main directly
• Validates every commit automatically via Jenkins
• Runs security scans and tests on every push
• Uses a Shared Library for reusable pipeline code
• Notifies the team on pass or fail
• Uses Multibranch — every branch gets its own pipeline