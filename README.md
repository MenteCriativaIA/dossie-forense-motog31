# 📑 Dossiê Forense de Resgate: Operação Motorola Moto G31

Relatório técnico pericial detalhando a análise do incidente, diagnóstico físico de eMMC/bad blocks e o processo de exfiltração automatizada de dados de mídia do WhatsApp.

## 🌐 Link Público da Página (GitHub Pages)

Você pode visualizar a página formatada em estilo pericial através do link:
👉 **[Dossiê Forense Motorola Moto G31](https://mentecriativaia.github.io/dossie-forense-motog31/)**

---

## 📌 Sumário Executivo

1. **Fenomenologia Inicial e Sintomas (O Início)**: Falha no pareamento QR Code, loop infinito no WhatsApp e retenção de 39,66 GB de dados.
2. **Diagnóstico Físico (A Causa-Raiz)**: Falha no MMC Self Test (`*#*#2486#*#*`), bad blocks na memória flash eMMC e colapso de RAM por I/O Timeout.
3. **A Guerra da Extração (O Resgate de Mídia)**: Hack de isolamento via ZArchiver (`media_pculta`) e exfiltração automatizada via ADB/Claude Desktop resgatando **95.255 arquivos (22 GB)** de mídia.
4. **O Paradoxo do Cofre de Texto (O Bloqueio Atual)**: Mensagens de 2026 contidas no banco mestre `msgstore.db` na partição `/data/data/com.whatsapp/databases/`.
5. **Análise do Colapso Final ("Terminando a configuração...")**: Trava física em setor danificado ao tentar montar o banco SQLite criptografado.
