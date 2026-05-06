# Standards & API Reference

> Project: Document Intelligence Platform · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO 19005 (PDF/A) — Archival PDF Standard**
- URL: https://pdfa.org/resource/iso-19005-pdfa/
- Defines a subset of PDF for long-term archiving by prohibiting features unsuitable for preservation (e.g., external font references, encryption). Versions: PDF/A-1 (2005), PDF/A-2 (2011), PDF/A-3 (2012). Any document intelligence platform targeting regulated industries (government, legal, finance) must correctly ingest and optionally output PDF/A-compliant files.

**ISO 14289 (PDF/UA) — PDF Universal Accessibility**
- URL: https://pdfa.org/resource/iso-14289-pdfua/
- Defines requirements for accessible PDF documents and applications using "Tagged PDF" to encode semantic structure. PDF/UA-2 (ISO 14289-2:2024) is the current version, aligned with PDF 2.0 (ISO 32000-2). Platforms extracting content from PDFs must preserve or produce structural tags to satisfy downstream accessibility compliance mandates.

**ISO/TR 22957 — Document Management: ECM Systems**
- URL: https://www.iso.org/standard/71605.html
- Technical report covering technologies used in enterprise content management (ECM), including OCR, indexing, scanning, workflow, and document services. Relevant for understanding the standards landscape a document intelligence platform must interoperate with when integrating into existing ECM deployments.

**ISO 19475:2021 — Document Management: Minimum Storage Requirements**
- URL: https://www.iso.org/standard/76865.html
- Specifies minimum requirements for the storage of electronic documents. Relevant for the storage and retention layer of a document intelligence platform, particularly when outputs must meet archival standards.

**ISO/IEC 27001 — Information Security Management**
- URL: https://www.iso.org/standard/27001
- The primary international standard for information security management systems (ISMS). Enterprise buyers of document intelligence platforms — especially those handling contracts, financial records, and health data — will require ISO/IEC 27001 certification or alignment as a procurement prerequisite.

**ISO/IEC 27701 — Privacy Information Management**
- URL: https://www.iso.org/standard/71670.html
- Extension to ISO/IEC 27001 covering privacy information management, mapping to GDPR controller and processor obligations. Relevant when a document intelligence platform processes personal data at scale.

---

### W3C & IETF Standards

**W3C Web Annotation Data Model**
- URL: https://www.w3.org/TR/annotation-model/
- Defines a structured JSON-LD model for attaching annotations to document regions, including text spans, bounding boxes, and media fragments. Increasingly used as a portable format for representing extraction results (entity spans, bounding boxes) in a way that can be consumed by downstream systems without vendor lock-in.

**W3C Web Annotation Protocol**
- URL: https://www.w3.org/TR/annotation-protocol/
- Describes the HTTP transport layer for creating, managing, and retrieving annotations that conform to the Web Annotation Data Model. Provides a standard REST interface for annotation servers — directly applicable to platforms that expose extraction results as queryable annotations.

**W3C Web Annotation Vocabulary**
- URL: https://www.w3.org/TR/annotation-vocab/
- Defines the vocabulary terms (classes, properties, and values) used in the Web Annotation standards. Together with the Data Model and Protocol, forms a complete interoperability suite for document annotation.

**IETF RFC 7807 — Problem Details for HTTP APIs**
- URL: https://datatracker.ietf.org/doc/html/rfc7807
- Defines a standard JSON/XML format for conveying machine-readable error details in HTTP API responses. A document intelligence REST API should adopt RFC 7807 problem details for consistent, parseable error reporting across extraction failures, validation errors, and quota limits.

**IETF RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines the `Link` header field and link relation types for expressing relationships between web resources. Relevant for pagination, async job status polling, and HATEOAS-style navigation in a document intelligence REST API.

**IETF RFC 7519 — JSON Web Token (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Defines the JWT standard used by OAuth 2.0 and OpenID Connect for representing claims between parties. Required for stateless API authentication in multi-tenant document processing platforms.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1 (OAS 3.1)**
- URL: https://spec.openapis.org/oas/v3.2.0.html
- The de-facto standard for describing RESTful APIs. OAS 3.1 is a superset of JSON Schema 2020-12, enabling full JSON Schema validation of request/response bodies. All major document intelligence APIs (Azure, Google, AWS, Reducto) publish or generate OpenAPI specifications. An open-source platform should ship an OAS 3.1 spec from day one to enable SDK auto-generation and integration tooling.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/specification
- Used to define and validate the structured extraction output schemas (e.g., invoice fields, identity document fields, custom user-defined schemas). OAS 3.1 is a superset of JSON Schema 2020-12, so adopting both together gives full validation coverage.

**ALTO XML (Library of Congress)**
- URL: https://www.loc.gov/standards/alto/
- Analyzed Layout and Text Object — an XML schema for encoding the results of OCR, including word bounding boxes, confidence scores, layout zones, and reading order. Expected by archival and library digitisation systems. Relevant for outputting OCR results in a format compatible with existing digitisation workflows.

**hOCR**
- URL: https://kba.github.io/hocr-spec/
- An open de-facto standard encoding OCR results as HTML with embedded bounding-box metadata in `title` attributes. Widely produced by Tesseract and other open-source OCR engines. Relevant as an interoperability format for downstream tools that consume OCR output.

**OASIS CMIS 1.1 — Content Management Interoperability Services**
- URL: https://docs.oasis-open.org/cmis/CMIS/v1.1/CMIS-v1.1.html
- REST/SOAP protocol for interoperating with enterprise content management (ECM) repositories including SharePoint, Documentum, Alfresco, and OpenText. A document intelligence platform often needs to pull source documents from and push extraction results back into ECM systems via CMIS.

**PEPPOL / EN 16931 — European E-Invoicing Standards**
- URL: https://peppol.eu/; https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/eInvoicing
- The pan-European e-invoicing framework (PEPPOL BIS Billing 3.0) and the EU e-invoicing semantic data model (EN 16931). Mandatory for government procurement in many EU countries; increasingly required in private sector supply chains. Relevant for any document intelligence platform targeting AP/AR automation in European markets.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749)**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The industry-standard authorization framework used by all major document intelligence APIs. Authorization Code with PKCE for user-facing apps; Client Credentials for backend service-to-service authentication. Any API exposing document processing must support OAuth 2.0 token-based access control.

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer built on OAuth 2.0, providing standardised user authentication and identity tokens (ID tokens). Essential for multi-tenant SaaS deployments where user identity must be verified before allowing document access or extraction.

**HIPAA (Health Insurance Portability and Accountability Act)**
- URL: https://www.hhs.gov/hipaa/
- US federal regulation governing the protection of protected health information (PHI). A document intelligence platform handling clinical notes, prior authorisation forms, or insurance claims must implement HIPAA-required safeguards: encryption at rest and in transit, audit logging, access controls, and Business Associate Agreement (BAA) support.

**GDPR (General Data Protection Regulation)**
- URL: https://gdpr-info.eu/
- EU regulation governing the processing of personal data. Impacts document intelligence platforms by requiring: lawful basis for processing, data minimisation, purpose limitation, right to erasure, data residency options, and Data Processing Agreement (DPA) availability. All major commercial platforms (Azure, Google, AWS, Rossum) publish GDPR-aligned DPAs.

**SOC 2 Type II**
- URL: https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services
- AICPA auditing standard for service organisation controls covering security, availability, processing integrity, confidentiality, and privacy. Enterprise buyers consistently require SOC 2 Type II reports before approving document intelligence platforms for production use with sensitive data.

**NIST Cybersecurity Framework (CSF 2.0)**
- URL: https://www.nist.gov/cyberframework
- US government framework for managing cybersecurity risk across six functions: Govern, Identify, Protect, Detect, Respond, Recover. Increasingly referenced in enterprise security procurement questionnaires; alignment required for US federal and defense-adjacent buyers.

---

### MCP Server Specifications

**Model Context Protocol (MCP)**
- URL: https://modelcontextprotocol.io/
- Open protocol introduced by Anthropic (November 2024) and adopted by OpenAI, Google DeepMind, and others, standardising how AI agents and LLM applications connect to external tools, data sources, and services. MCP defines three primitives: Tools (functions the AI can call), Resources (read-only data), and Prompts (reusable templates). A document intelligence platform should publish an MCP server exposing: document ingestion as a Tool, extraction results as Resources, and common extraction prompt templates as Prompts — enabling AI agents to natively query and process documents without bespoke integration code.
- Transport methods: STDIO (local) and HTTP+SSE (remote).
- SDK: https://github.com/modelcontextprotocol

---

## Similar Products — Developer Documentation & APIs

### Azure Document Intelligence

- **Description:** Microsoft's cloud-based document processing service offering pre-built and custom models for OCR, form extraction, layout analysis, and classification. Part of Azure AI Foundry (2025+).
- **API Documentation:** https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/
- **SDKs/Libraries:** C#/.NET (`Azure.AI.FormRecognizer`), Java (`azure-ai-documentintelligence`), JavaScript/TypeScript (`@azure/ai-form-recognizer`), Python (`azure-ai-formrecognizer`)
- **Developer Guide:** https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api
- **Standards:** REST/JSON; OpenAPI-aligned; async job polling pattern
- **Authentication:** Azure Entra (AAD) + API key; OAuth 2.0 bearer tokens

---

### Google Document AI

- **Description:** Google Cloud's document processing platform with pre-built processors (OCR, invoice, ID, form) and generative AI-powered custom extractors trained on as few as 10 documents.
- **API Documentation:** https://docs.cloud.google.com/document-ai/docs
- **SDKs/Libraries:** Python (`google-cloud-documentai`), Java, Node.js, Go (via `googleapis`)
- **Developer Guide:** https://docs.cloud.google.com/document-ai/docs/send-request
- **Standards:** REST/JSON; gRPC; Cloud Events for event-driven processing
- **Authentication:** Google OAuth 2.0; service account keys; Workload Identity Federation

---

### AWS Textract

- **Description:** Amazon's document analysis service for text, handwriting, forms, tables, layouts, signatures, and invoices. Tight integration with S3, Step Functions, and Amazon A2I for human review.
- **API Documentation:** https://docs.aws.amazon.com/textract/latest/dg/what-is.html
- **SDKs/Libraries:** Python (boto3), Java (AWS SDK v2), .NET, JavaScript/TypeScript, Go, Ruby, PHP
- **Developer Guide:** https://docs.aws.amazon.com/textract/latest/dg/getting-started.html
- **Standards:** REST/JSON; AWS Signature v4 for authentication; async job pattern (StartDocumentAnalysis / GetDocumentAnalysis)
- **Authentication:** AWS IAM; access key + secret; IAM roles (preferred)

---

### Unstructured.io

- **Description:** Open-source ETL platform for converting 64+ document types into LLM-ready structured data. Offers OSS Python library, no-code Platform UI, and REST API with 71+ connectors.
- **API Documentation:** https://docs.unstructured.io/platform/api/overview
- **SDKs/Libraries:** Python (`unstructured-python-client`); JavaScript SDK
- **Developer Guide:** https://docs.unstructured.io/api-reference/api-services/examples
- **Standards:** REST/JSON; API base URL `https://platform.unstructuredapp.io/api/v1`
- **Authentication:** API key (header-based)

---

### Reducto

- **Description:** API-first document parsing platform combining computer vision with VLMs. Core endpoints: Parse, Split, Extract, Edit. Designed for LLM pipeline and RAG ingestion. $108M funded.
- **API Documentation:** https://docs.reducto.ai/overview
- **SDKs/Libraries:** Python (`reducto-python-sdk`), Node.js (`reductoai` on npm), Go
- **Developer Guide:** https://docs.reducto.ai/
- **Standards:** REST/JSON; LLM-friendly API reference at `https://llms.reducto.ai/`
- **Authentication:** API key (Bearer token)

---

### LlamaParse (LlamaIndex)

- **Description:** GenAI-native document parser supporting instruction-driven extraction, JSON/Markdown output, and deep integration with LlamaIndex RAG pipelines and LangChain. MIT-licensed core.
- **API Documentation:** https://www.llamaindex.ai/llamaparse
- **SDKs/Libraries:** Python (`llama-parse` on PyPI); LlamaIndex framework integration
- **Developer Guide:** https://docs.cloud.llamaindex.ai/llamaparse/getting_started
- **Standards:** REST/JSON (LlamaCloud); cloud API key authentication
- **Authentication:** API key via LlamaCloud account

---

### Rossum

- **Description:** AI-native document capture platform focused on AP invoice automation, e-invoicing compliance, 3-way matching, and multi-ERP integration. Supports 276 OCR languages.
- **API Documentation:** https://elis.rossum.ai/api/docs/
- **SDKs/Libraries:** Python SDK available; REST API primarily
- **Developer Guide:** https://developers.rossum.ai/
- **Standards:** REST/JSON; webhook events for document state transitions; UBL/XML (e-invoicing)
- **Authentication:** Token-based authentication; OAuth 2.0 support

---

### ABBYY Vantage

- **Description:** Low-code IDP platform with pre-trained AI Skills, 30+ year OCR pedigree, native RPA platform connectors (UiPath, Automation Anywhere, Blue Prism), and CMIS ECM integration.
- **API Documentation:** https://www.abbyy.com/vantage/developer/
- **SDKs/Libraries:** REST API; FlexiCapture SDK for on-premise (.NET, Java)
- **Developer Guide:** https://help.abbyy.com/en-us/vantage/
- **Standards:** REST/JSON; CMIS 1.1 for ECM integration; RPA connector standards (UiPath Activities, AA SDK)
- **Authentication:** OAuth 2.0; API key

---

### Hyperscience (Hypercell)

- **Description:** Enterprise IDP platform with industry-leading handwriting recognition, modular ML+LLM routing, and 99% accuracy claims. Gartner Magic Quadrant Leader (2025). Available on AWS and Azure Marketplace.
- **API Documentation:** https://hyperscience.ai/developers (enterprise access)
- **SDKs/Libraries:** REST API; enterprise SDK on request
- **Developer Guide:** Available via enterprise onboarding
- **Standards:** REST/JSON; AWS and Azure marketplace deployment standards
- **Authentication:** OAuth 2.0; enterprise SSO integration

---

## Notes

- **ALTO XML and hOCR** are de-facto standards in archival and library digitisation communities but are largely absent from commercial IDP platforms. An open-source project targeting archival or academic markets should include ALTO XML output as a first-class format.
- **CMIS** is declining in newly built ECM systems but remains critical for integration with legacy SharePoint, Documentum, and OpenText deployments common in large enterprises and government.
- **MCP** is rapidly emerging as the integration standard for AI agent frameworks. Early adoption of an MCP server would differentiate an open-source document intelligence platform by enabling native use by Claude, ChatGPT, Gemini, and other agentic AI systems without bespoke integration code.
- **PEPPOL / EN 16931** e-invoicing mandates are spreading globally (EU mandatory from 2026+, Saudi Arabia, Singapore, India already live). Any platform targeting AP automation should plan for structured e-invoice ingestion alongside traditional PDF/scan workflows.
- **JSON Lines (JSONL)** is emerging as a practical batch output format for large document extraction jobs; while not a formal standard, it is broadly interoperable with data pipelines and LLM fine-tuning toolchains.
