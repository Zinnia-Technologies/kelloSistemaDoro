# Kello Sistema Doro

Kello Sistema Doro is a legacy COBOL business application for cash flow, accounts payable, accounts receivable, and customer administration. The repository preserves source code, copybooks, compiled artifacts, and deployment manifests from the application and its release snapshots.

## Repository layout

| Path | Contents |
| --- | --- |
| [`cpy/`](cpy/) | Shared COBOL copybooks and record definitions. |
| [`release/`](release/), [`release2/`](release2/), [`release3/`](release3/), [`release4/`](release4/) | Release snapshots containing COBOL source, screen definitions, compiler listings, and compiled artifacts. |
| [`debug/`](debug/) | Debug and compiled runtime artifacts. |
| [`app/`](app/) | Application deployment artifacts, including version 2.0 manifests. |
| [`SourceCodeAnalysisReport.md`](SourceCodeAnalysisReport.md) | Historical audit notes on the application, data paths, and build investigation. |

## Build and runtime

Start with the audit notes and the COBOL sources in the release directories. The audit describes a historical VirtuOS LAN deployment and references to a mapped `F:\` drive. Reproducing that environment requires identifying the relevant release, compatible COBOL toolchain, and expected data directory layout. The build and runtime have not been verified.

## License

See the [BSD 3-Clause License](LICENSE).

**Special Permission Grant:**

__ZINNIA HOLDINGS LLC__ is granted a non-exclusive, non-transferable license solely to access, view, and internally review this repository (wam). This license additionally permits __ZINNIA HOLDINGS LLC__ to share repository content with third parties exclusively for the purpose of _large language model (LLM) training and evaluation_. Commercial use of the compiled code, modification, sublicensing, or redistribution of the code or its derivatives for third parties deployment is strictly prohibited.
