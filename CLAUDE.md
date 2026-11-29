# ApisLM (honey)

Beekeeping IoT and local-AI ecosystem. Python and TypeScript. MIT licensed.

## Layout
ApisLM_Desktop_App (Electron), ApisLM_Hardware, ApisLM_IoT_Edge, ApisLM_Local_AI, ApisLM_Local_Backend,
ApisLM_Mobile_Edge (submodule), ApisLM_SDK, ApisLM_Self_Evolution, ApisLM_Workspace (submodule, Next.js cloud dashboard), k8s.
Read ARCHITECTURE.md first.

## Run
- Local stack: `docker compose up` (docker-compose.yml). `make` targets are in the Makefile. Windows helper scripts are PowerShell (*.ps1).
- Deploy config: render.yaml (Render), k8s/ (Kubernetes), dashboard on Vercel.
- CI: .github/workflows/production-ci.yml builds and pushes Docker images with repo secrets.

## Rules
- Never commit .env, keys, tokens, passwords or node_modules. Use `.env.example` for variable names.
- Known problem to fix: hard-coded secrets in ApisLM_IoT_Edge/main.cpp (device token) and ApisLM_Local_Backend/SDR_Module/local_crm_sender.py (mail password). Move them to environment variables after the owner rotates the real values.
- Use a Gmail app password or a transactional email service for SMTP, never the account password.
- Ask before: touching CI secrets, Docker publishing, hardware/IoT firmware, submodule pointers.
