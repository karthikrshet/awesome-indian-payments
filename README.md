# Awesome Indian Payments [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source SDKs, tools and resources for building payments in India: Razorpay, PhonePe, Cashfree, Paytm, PayU, UPI, GST, IFSC, Aadhaar and ONDC.

[![GitHub stars](https://img.shields.io/github/stars/karthikrshet/awesome-indian-payments?style=flat)](https://github.com/karthikrshet/awesome-indian-payments/stargazers) [![Last commit](https://img.shields.io/github/last-commit/karthikrshet/awesome-indian-payments)](https://github.com/karthikrshet/awesome-indian-payments/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

Building payments in India means handling UPI, several gateways, GST and a lot of Indian-specific data formats. This list gathers the open-source SDKs, local testing tools, validators and reference projects that save Indian developers time.

**68 hand-picked projects**, reviewed and updated every week. If this list saves you time, star it so other developers can find it too.

## Contents

- [Razorpay](#razorpay)
- [PhonePe](#phonepe)
- [Cashfree](#cashfree)
- [Paytm, PayU and CCAvenue](#paytm-payu-and-ccavenue)
- [Payment Orchestration](#payment-orchestration)
- [Local Testing and Emulators](#local-testing-and-emulators)
- [UPI](#upi)
- [AI Agents and MCP](#ai-agents-and-mcp)
- [Bank Data and IFSC](#bank-data-and-ifsc)
- [Validators: Aadhaar, PAN, GSTIN](#validators-aadhaar-pan-gstin)
- [GST, Invoicing and Tax](#gst-invoicing-and-tax)
- [Personal Finance](#personal-finance)
- [ONDC](#ondc)
- [More Awesome Lists](#more-awesome-lists)
- [Contributing](#contributing)

## Razorpay

- [razorpay-node](https://github.com/razorpay/razorpay-node) - Official Node.js SDK.
- [razorpay-python](https://github.com/razorpay/razorpay-python) - Official Python SDK.
- [razorpay-php](https://github.com/razorpay/razorpay-php) - Official PHP SDK.
- [razorpay-java](https://github.com/razorpay/razorpay-java) - Official Java SDK.
- [razorpay-go](https://github.com/razorpay/razorpay-go) - Official Go SDK.
- [razorpay-ruby](https://github.com/razorpay/razorpay-ruby) - Official Ruby SDK.
- [razorpay-dot-net](https://github.com/razorpay/razorpay-dot-net) - Official .NET SDK.
- [react-native-razorpay](https://github.com/razorpay/react-native-razorpay) - React Native wrapper for Razorpay checkout.
- [razorpay-flutter](https://github.com/razorpay/razorpay-flutter) - Flutter plugin for Razorpay.
- [razorpay-android-sample-app](https://github.com/razorpay/razorpay-android-sample-app) - Sample Android checkout integration.
- [blade](https://github.com/razorpay/blade) - The design system that powers Razorpay.

**[Back to top](#contents)**

## PhonePe

- [phonepe-pg-sdk-java](https://github.com/PhonePe/phonepe-pg-sdk-java) - PhonePe payment gateway SDK for Java.
- [phonepe-pg-sdk-python](https://github.com/PhonePe/phonepe-pg-sdk-python) - PhonePe payment gateway SDK for Python.
- [phonepe-pg-sdk-flutter](https://github.com/PhonePe/phonepe-pg-sdk-flutter) - PhonePe payment gateway SDK for Flutter.
- [pulse](https://github.com/PhonePe/pulse) - Data behind the PhonePe Pulse digital payments report.

**[Back to top](#contents)**

## Cashfree

- [cashfree-pg-sdk-nodejs](https://github.com/cashfree/cashfree-pg-sdk-nodejs) - Cashfree payment gateway SDK for Node.js.
- [cashfree-pg-sdk-python](https://github.com/cashfree/cashfree-pg-sdk-python) - Cashfree payment gateway SDK for Python.
- [cashfree-pg-sdk-java](https://github.com/cashfree/cashfree-pg-sdk-java) - Cashfree payment gateway SDK for Java.
- [react-native-cashfree-pg-sdk](https://github.com/cashfree/react-native-cashfree-pg-sdk) - React Native integration sample.
- [payments-icons-library](https://github.com/cashfree/payments-icons-library) - Icons for most Indian payment methods in many sizes.

**[Back to top](#contents)**

## Paytm, PayU and CCAvenue

- [paytm-pg-php-sdk](https://github.com/paytm/paytm-pg-php-sdk) - Paytm payment gateway SDK for PHP.
- [Paytm_Payments_Android_Sample_Apps](https://github.com/paytm/Paytm_Payments_Android_Sample_Apps) - Paytm Android sample apps.
- [payu](https://github.com/tzsk/payu) - PayU gateway for Laravel with payment verification.
- [python-pay-ccavenue](https://github.com/kdpisda/python-pay-ccavenue) - CCAvenue integration for Python.

**[Back to top](#contents)**

## Payment Orchestration

Route across gateways, retry smartly and reconcile.

- [hyperswitch](https://github.com/juspay/hyperswitch) - Juspay's open-source, PCI-compliant composable payments platform.
- [hyperswitch-web](https://github.com/juspay/hyperswitch-web) - Web SDK for Hyperswitch checkout.
- [hyperswitch-control-center](https://github.com/juspay/hyperswitch-control-center) - Dashboard for managing Hyperswitch.
- [decision-engine](https://github.com/juspay/decision-engine) - Open-source routing engine for payment processing.
- [hyperswitch-card-vault](https://github.com/juspay/hyperswitch-card-vault) - Rust storage system for sensitive card data.
- [hyperswitch-reconciliation](https://github.com/juspay/hyperswitch-reconciliation) - Modular reconciliation engine in Rust.
- [InvarPay](https://github.com/karthikrshet/InvarPay) - AI-native payment orchestration and reconciliation modeled on high-concurrency gateways.
- [hyperswitch-prism](https://github.com/juspay/hyperswitch-prism) - One library to integrate many payment processors.
- [hyperswitch-encryption-service](https://github.com/juspay/hyperswitch-encryption-service) - Open-source encryption and key management service.

**[Back to top](#contents)**

## Local Testing and Emulators

Test integrations offline, without real money or sandbox limits.

- [SandPay](https://github.com/karthikrshet/SandPay) - Razorpay, PhonePe, Cashfree, PayU and Paytm emulators on localhost, with UPI flows.
- [localpay](https://github.com/karthikrshet/localpay) - Free local emulator of the Razorpay API for offline testing.
- [payment-gateway](https://github.com/karthikrshet/payment-gateway) - Full-stack payment gateway simulation modeled on Stripe.
- [devstack](https://github.com/razorpay/devstack) - Razorpay's DevX cloud-on-laptop setup.

**[Back to top](#contents)**

## UPI

- [upiqr](https://github.com/bhar4t/upiqr) - TypeScript library that generates NPCI UPI QR codes and intent links.
- [linkpe](https://github.com/PtPrashantTripathi/linkpe) - Node.js API for shareable UPI payment links.
- [upi-pg](https://github.com/Centre-for-Information-Technology-India/upi-pg) - Free UPI QR code and payment link generator.
- [upi-qr-code-payment-for-woocommerce](https://github.com/knit-pay/upi-qr-code-payment-for-woocommerce) - Direct UPI QR payments for WooCommerce stores.
- [YouPI-PG](https://github.com/youpi-pg/YouPI-PG) - Self-hosted UPI and COD payment gateway.
- [quick-upi](https://github.com/BioHazard786/quick-upi) - Android app that generates UPI QR codes from a Quick Settings tile.

**[Back to top](#contents)**

## AI Agents and MCP

Let agents work with Indian payment and data APIs.

- [razorpay-mcp-server](https://github.com/razorpay/razorpay-mcp-server) - Razorpay's official MCP server.
- [cashfree-mcp](https://github.com/cashfree/cashfree-mcp) - Cashfree MCP server.
- [agent-skills](https://github.com/cashfree/agent-skills) - Cashfree skills for AI agents.
- [agent-tools-js](https://github.com/cashfree/agent-tools-js) - Cashfree tools for JavaScript agents.
- [MCP-India-Stack](https://github.com/rehan1020/MCP-India-Stack) - MCP server for GSTIN, IFSC, PAN, UPI, pincode and HSN/SAC lookups.
- [Paylane-Support-Agent](https://github.com/karthikrshet/Paylane-Support-Agent) - Payments support agent for refunds, card verification and escalations with a policy guard.
- [ekam](https://github.com/karthikrshet/ekam) - MCP proxy that stops agents from charging or refunding twice when a tool call is retried.

**[Back to top](#contents)**

## Bank Data and IFSC

- [ifsc](https://github.com/razorpay/ifsc) - IFSC codes dataset and libraries.
- [ifsc-api](https://github.com/razorpay/ifsc-api) - Standalone API for IFSC lookups.
- [Indian-Banks-Data](https://github.com/kaustubhk24/Indian-Banks-Data) - Free API and dataset for Indian bank details.

**[Back to top](#contents)**

## Validators: Aadhaar, PAN, GSTIN

- [anon-aadhaar](https://github.com/anon-aadhaar/anon-aadhaar) - Zero-knowledge protocol to prove Aadhaar identity privately.
- [pyaadhaar](https://github.com/tanmoysrt/pyaadhaar) - Decodes Aadhaar QR codes and XML.
- [format-utils](https://github.com/mastermunj/format-utils) - Validates Indian mobile, PAN, Aadhaar, GST and more.
- [bharat-utils](https://github.com/Yogeshwaran73/bharat-utils) - Zero-dependency helpers for PAN, GSTIN, IFSC, UPI and rupee formatting.

**[Back to top](#contents)**

## GST, Invoicing and Tax

- [india-compliance](https://github.com/resilient-tech/india-compliance) - GST and TDS compliance for ERPNext: e-invoice, e-waybill and returns.
- [erpnext](https://github.com/frappe/erpnext) - Open-source ERP widely used by Indian businesses.
- [Free-GST-Billing-Software](https://github.com/IamRamgarhia/Free-GST-Billing-Software) - Free GST invoice and billing software.
- [itr-prep-skill](https://github.com/NidheeshJain/itr-prep-skill) - Claude skill that prepares Indian ITR filings.
- [simple-invoicing-free-gst-billing-software](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software) - GST invoices, credit notes and e-way bills as PDF with GSTR-1 JSON export.

**[Back to top](#contents)**

## Personal Finance

- [trailcut](https://github.com/karthikrshet/trailcut) - Plans a tax-smart Regular to Direct mutual fund switch from your CAS statement.
- [go-financial](https://github.com/razorpay/go-financial) - Go port of numpy-financial functions.

**[Back to top](#contents)**

## ONDC

- [ONDC-Protocol-Specs](https://github.com/ONDC-Official/ONDC-Protocol-Specs) - ONDC open API specifications.
- [developer-docs](https://github.com/ONDC-Official/developer-docs) - ONDC developer documentation.
- [reference-implementations](https://github.com/ONDC-Official/reference-implementations) - ONDC reference apps.
- [py-protocol-layer](https://github.com/ONDC-Official/py-protocol-layer) - Python protocol layer that abstracts ONDC details.

**[Back to top](#contents)**

## More Awesome Lists

Other curated lists from the same maintainer:

- [Awesome Tech Jobs India](https://github.com/karthikrshet/awesome-tech-jobs-india) - open AI, data and software jobs in India, updated every day.
- [Awesome MCP Security](https://github.com/karthikrshet/awesome-mcp-security) - open-source tools, scanners, gateways, guardrails and guides for securing Model Context Protocol (MCP) servers, AI agents and agent skills.
- [Awesome AI Agent Reliability](https://github.com/karthikrshet/awesome-ai-agent-reliability) - open-source tools for making AI agents reliable in production.
- [Awesome Claude Skills](https://github.com/karthikrshet/awesome-claude-skills) - Claude skills, Claude Code plugins and agent skills (SKILL.md) for engineering, design, writing, marketing, research, security and fundraising.
- [Awesome Coding Agents](https://github.com/karthikrshet/awesome-coding-agents) - open-source AI coding agents, terminal agents, IDE agents, autonomous SWE agents, harnesses, code-context tools and benchmarks.
- [Awesome Open Source Projects](https://github.com/karthikrshet/awesome-open-source-projects) - open source projects by the curator and the community, where anyone can add their own.
- [Awesome Local Emulators](https://github.com/karthikrshet/awesome-local-emulators) - tools that run clouds, databases, payment gateways and AI APIs on your own machine.
- [Awesome Final Year Projects](https://github.com/karthikrshet/awesome-final-year-projects) - projects that computer science students can run, study and build on.
- [Awesome Indian Language AI](https://github.com/karthikrshet/awesome-indian-language-ai) - speech, translation and language model tools for Indian languages.

## Contributing

Know a project that belongs here? Pull requests are welcome. Star this repository first, read the [contributing guide](CONTRIBUTING.md), then add one line in the right section. Please also follow the author, [karthikrshet](https://github.com/karthikrshet), to see new lists and updates.

**The rules in short**

- Open source, maintained, and the install steps work.
- The line is true, and it says if an account, a payment or a hosted service is needed.
- Safe: no malware, no hidden instructions and no secret data collection.
- Say if the project is yours.
- No spam, no fake stars and no paid places. The [GitHub rules](CONTRIBUTING.md#github-rules) apply to everyone.

Found a broken link or an archived project? [Open an issue](https://github.com/karthikrshet/awesome-indian-payments/issues/new/choose).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

Curated by [Karthik Rajesh Shet](https://github.com/karthikrshet) ([karthikshet.com](https://karthikshet.com)). To the extent possible under law, the curator has waived all copyright to this list.
