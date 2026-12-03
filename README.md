# 🔥 CTF FortiGate 7.6 — Simulador Interativo de CLI

Simulador web interativo de linha de comando (CLI) do **FortiOS 7.6**, desenvolvido no formato Capture The Flag (CTF) para prática de redes, firewall e troubleshooting sem depender de máquinas virtuais (EVE-NG/GNS3).

🔗 **Acesse o laboratório online:** `https://SEU-USUARIO.github.io/ctf-fortigate-cli/`

---

## 🎯 Trilhas Disponíveis

1. **Modo Guiado (`guiado.html`):** Passo a passo didático explicando o raciocínio de redes, máscaras e a sequência exata de comandos no FortiOS.
2. **Desafio Livre (`desafio.html`):** Cenário realista de troubleshooting com dicas progressivas, exigindo investigação via `diagnose debug flow`, `get router info` e `show`.

## 🧩 Conteúdo Abordado (8 Desafios)

* **Etapa 1:** Roteamento estático padrão (`0.0.0.0/0`), Firewall Policy e SNAT.
* **Etapa 2:** Publicação de serviços internos com Virtual IP (VIP / DNAT).
* **Etapa 3:** Redundância de links WAN (Failover com Administrative Distance).
* **Etapa 4:** Túnel VPN IPsec Site-to-Site (IKEv2, Phase 1, Phase 2 e seletores).
* **Etapa 5:** Cluster de Alta Disponibilidade (HA Ativo-Passivo, Priority, Override e Port Monitor).
* **Bônus 1:** Precedência e ordenação de políticas (`move ... before`).
* **Bônus 2:** Balanceamento de carga ECMP baseado em peso (`weight-based`).
* **Bônus 3:** Criação de Address Objects, Address Groups e Custom Services.

## ⚙️ Recursos do Terminal Simulado

* Autocompletar com `TAB` e ajuda contextual com `?`.
* Suporte a abreviações de comandos (ex: `conf sys int`) e filtros com `| grep`.
* Simulação de diagnóstico de fluxo de pacotes (`diagnose debug flow`).