# Privacy-first AI invoicing automation for Brazil's national e-invoice portal

**English** · [Português](README.pt-BR.md)

A local Python + Playwright tool that fills out Brazilian service invoices (NFS-e) on the government's national portal, the [Emissor Nacional](https://www.nfse.gov.br/EmissorNacional), from a spreadsheet. A human approves every invoice before it is issued, and the PDF is then emailed to the client after an anti-mix-up check.

It also ships with a **Claude skill** and a **Claude Code agent** that help run and maintain the tool, designed so that **the AI never sees client data**.

> Built for a real healthcare practice that issues invoices to individual patients, where client data is sensitive and legally protected. The tax codes are configurable, so the same approach works for any service business on the Simples Nacional regime.

## The problem

Every service business in Brazil must issue an electronic service invoice (NFS-e) for each sale. On the national portal, that means three screens and about 25 fields per invoice: dependent dropdowns, tax classification codes, and a tax reform section (IBS/CBS) added in 2026. For a practice with many individual clients, this is hours of repetitive, error-prone work every month.

The obvious fix is an AI agent that fills the form. But in a healthcare setting, client names, taxpayer IDs (CPF) and emails cannot be sent to an AI provider or any third party. **The challenge was to get the benefit of AI-assisted automation without exposing a single record of client data.**

## The solution

The AI and the client data are kept on opposite sides of a hard boundary:

```mermaid
flowchart LR
    U[Operator] -->|types client name| P[Local program<br/>Python + Playwright]
    S[(Spreadsheet<br/>stays on the PC)] -->|read locally| P
    P -->|fills the form| G[Government portal<br/>nfse.gov.br]
    P -->|"EMIT NOW?" approval| U
    P -->|PDF + anti-mix-up check| E[Email to the client]
    A[Claude skill / agent] -.->|status codes only| P
    A -.-x|never reads| S
```

- **The program does the data work, locally.** It reads the spreadsheet on the user's own computer, fills in the portal's requested information and saves the PDF. Client data is sent only to the government's portal and to the email server configured by the user, and nowhere else.
- **The AI does the operations work, blind.** The Claude skill helps with running and maintaining the program: starting it, reading sanitized error logs and fixing selectors when the portal changes. The skill explicitly forbids reading the spreadsheet, the PDFs, the invoice folder or the screen while data is displayed. The programs return only status codes to the AI, such as `ENVIO_OK` or `ENVIO_ERRO: <reason without data>`.

## Safety by design

- **Human in the loop.** The program stops at the review screen and only clicks *Emit* after an explicit "Yes" in a local confirmation dialog, where the default answer is No. If any field is still pending, it doesn't even offer to emit.
- **One allowed click.** A `PROIBIDO_CLICAR` ("forbidden to click") guard blocks every automated click on buttons such as *Emit*, *Transmit* or *Sign*, except the single click inside `emitir_e_baixar()`.
- **CAPTCHAs stay human.** The portal asks for a CAPTCHA before the PDF download, and the user always solves it. The tool never automates or bypasses it.
- **No duplicate invoices.** If the *Emit* click fails or goes unconfirmed, the tool tells the user to check the portal before trying again. PDFs are never overwritten.
- **Anti-mix-up email check.** Before emailing, the tool cross-checks the file name against the spreadsheet, the client's CPF inside the PDF, their full name inside the PDF and the invoice number in both places. It also flags look-alike names ("Souza" vs "Sousa"). A local "SEND NOW?" dialog is always shown.
- **Sanitized logs.** `log()` strips names, CPFs, emails and long numbers. A diagnostic mode maps the portal's screens using dummy data only.
- **No secrets in code.** The email app password lives in the Windows Credential Manager. The digital certificate is selected by an Edge policy scoped to `nfse.gov.br` only, so there are no `.pfx` files and no stored certificate passwords.
- **No network port for the browser.** By default the browser is driven through Playwright's internal pipe, so no other program on the computer can connect to the logged-in session.
- **Confidentiality gate for the repo itself.** `tools/checar_sigilo.py` scans the repository for CPFs, company IDs (CNPJ), emails, phone numbers, user paths and a private term list before anything is published.

## Engineering highlights

- **Resilient form automation on a changing government site.** The portal uses Select2 and Chosen dropdowns with cascading dependencies (City → Tax code → Municipal code, CST → Classification). The tool drives them through jQuery and verifies the visible text. When the portal reshuffled its fields in December 2026, the fix was a reordering in a single function, `montar_telas()`.
- **Certificate login without user friction.** A small PowerShell script writes Edge's `AutoSelectCertificateForUrls` policy only for `nfse.gov.br`, so the login works with the company's digital certificate and other government sites keep asking.
- **Robust PDF capture.** The tool waits for the human-solved CAPTCHA and then catches the PDF through whichever path delivers it first: a download event, a PDF tab or a new file in Downloads. It validates the `%PDF-` header and reads the invoice number with `pypdf`.

## Tech stack

Python 3.10+ · Playwright · openpyxl · pypdf · Tkinter (local dialogs) · PowerShell · Windows Credential Manager · Claude skills and Claude Code agents

## Repository layout

```
src/
  nf_emissor.py            # fills and emits the invoice (local)
  enviar_nf.py             # emails the PDF with the anti-mix-up check
  config.example.json      # tax codes and settings (fictitious values)
  *.bat / *.ps1            # Windows installers and launchers
  .claude/agents/          # Claude Code agent that only runs enviar_nf.py
skill/SKILL.md             # Claude skill: how the AI may (and may not) help
tools/checar_sigilo.py     # confidentiality scanner run before publishing
```

> **Language note:** the code, the local dialogs and the skill are in Portuguese, because the tool automates a Brazilian government portal and has to match its labels exactly.

## Quick start

1. Install Python 3.10+ on Windows (check "Add python.exe to PATH").
2. Copy `src/config.example.json` to `config.json` and fill in your company ID (CNPJ), city, tax codes (confirm them with your accountant), spreadsheet name and email settings.
3. Run `Instalar.bat`, then run `Configurar_Certificado.bat` once as administrator.
4. Run `Emitir_NF.bat`, pick the client in the local window, review the invoice and approve it.

The full step-by-step guide, in Portuguese, is in [README.pt-BR.md](README.pt-BR.md).

## Disclaimer

This is an independent project with no affiliation with Brazil's Federal Revenue Service or the national NFS-e portal. The portal changes often, so review every invoice before approving it. The example tax codes are not tax advice.

## License

[MIT](LICENSE)

## Author

Built by **Daniel Sayon**, digital growth and AI consultant based in São Paulo. [LinkedIn](https://www.linkedin.com/in/growth-manager-daniel-sayon/)
