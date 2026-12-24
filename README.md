# Amazon Seller Risk Audit Engine

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Open Source](https://img.shields.io/badge/Open%20Source-%E2%9D%A4-red)](https://github.com/rairaheem959-tech/amazon-seller-risk-audit)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> An open-source evaluation engine to help Amazon Sellers assess account suspension risk before Amazon enforces penalties.

**Try it live:** the full version runs as the free [Amazon Account Risk Audit](https://elitereinstatementpros.com/account-risk-audit/) tool, built and maintained by [Elite Reinstatement Pros](https://elitereinstatementpros.com/).

## Why This Matters

Amazon's policies and enforcement change over time, so no self-assessment can predict an account decision. Amazon enforcement is opaque and unpredictable. This project open-sources the core risk-scoring logic so any developer, agency, or seller can build their own diagnostic tools on top of it.

## Features

- Covers **Section 3**, IP violations, Dropshipping policy, OTDR thresholds, and Supply Chain Authenticity
- JSON-based question bank that is easy to update when Amazon changes TOS
- Lightweight scoring engine in vanilla JavaScript (no dependencies)
- Embeddable in React, WordPress, or any web application
- Community-maintained to stay current with Amazon policy changes

## Repository Structure

```
amazon-seller-risk-audit/
├── data/
│   └── questions.json     # Core checklist of Amazon policy risk vectors
├── src/
│   ├── logic.js           # Scoring engine that calculates risk level from answers
│   └── index.html         # Barebones implementation example
└── README.md
```

## Quick Start

```bash
git clone https://github.com/rairaheem959-tech/amazon-seller-risk-audit.git
cd amazon-seller-risk-audit
```

Then serve the folder and open the example page (browsers block loading the JSON from a `file://` page):

```bash
python3 -m http.server 8000
# open http://localhost:8000/src/index.html
```

### Use it in Node.js

```js
const RiskAuditEngine = require('./src/logic.js');
const questions = require('./data/questions.json');

const engine = new RiskAuditEngine(questions);
const result = engine.calculateRisk([
  { questionId: 'q1', selectedOptionIndex: 1 },
  { questionId: 'q2', selectedOptionIndex: 0 }
]);

console.log(result.riskLevel, result.percentage + '%');
console.log(result.criticalFindings);
```

## Policy Categories Covered

| Category | Risk Factors |
|---|---|
| Supply Chain Authenticity | Wholesale invoices, authorized distributors |
| Account Health Metrics | ODR, Late Shipment Rate, OTDR thresholds |
| Related Accounts (Section 3) | Shared IPs, VA credentials, linked accounts |
| Intellectual Property | IP complaints, brand registry, counterfeit risk |

## Learn More About Each Risk Area

Plain-English guides on the policies behind each category:

- [Amazon Section 3 suspensions explained](https://elitereinstatementpros.com/suspension-guides/section-3/)
- [Related and linked accounts](https://elitereinstatementpros.com/resource-guides/related-accounts/)
- [Inauthentic and supply chain complaints](https://elitereinstatementpros.com/resource-guides/inauthentic-complaint/)
- [Amazon IP complaints](https://elitereinstatementpros.com/amazon-ip-complaint/)
- [Order defect rate (ODR)](https://elitereinstatementpros.com/resource-guides/odr/)
- [Dropshipping policy violations](https://elitereinstatementpros.com/amazon-dropshipping-violation/)
- [Signs your account is at risk of deactivation](https://elitereinstatementpros.com/resource-guides/account-at-risk-of-deactivation/)

## Contributing

We welcome pull requests! Amazon frequently updates its policies (Supply Chain standards, OTDR thresholds, Section 3 enforcement criteria). If you spot a policy change:

1. Fork the repository
2. Update `data/questions.json` with the new or revised question
3. Submit a Pull Request with a link to the Amazon policy source

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines and the question schema.

## Integration Examples

This engine can be embedded in:
- **WordPress** via a custom plugin using the JSON data
- **React** as a multi-step form component
- **Node.js** backend for API-based risk scoring

## License

MIT License - free to use, modify, and distribute. See [LICENSE](LICENSE) for details.

---
*Maintained by [Elite Reinstatement Pros](https://elitereinstatementpros.com/), Amazon seller reinstatement specialists. Try the live [Account Risk Audit](https://elitereinstatementpros.com/account-risk-audit/).*
