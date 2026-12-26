![AI Clipper](images/banner.png)

# AI Clipper

**Corta lives e vídeos em clipes verticais com IA, direto no seu computador.** Você revisa e aprova; ele publica nas suas contas. *(English and Español below.)*

- Grava lives da Twitch e da Kick em tempo real, pega a última live, os clipes mais vistos do canal e vídeos do computador.
- IA local escolhe os melhores momentos, um juiz com visão confere, e gera clipes 9:16 legendados com título, gancho e hashtags.
- Você escolhe o enquadramento e a capa de cada clipe.
- Detecta e tira música protegida, mantendo a voz.
- Revisão no app ou no Telegram, publicação em YouTube, TikTok, Instagram e Facebook, métricas e aprendizado com as suas decisões. No TikTok, por enquanto o app só publica em privado; para sair público, ele prepara tudo e você posta à mão. [Como cada plataforma funciona](https://www.aiclipper.com.br/pt/features).
- **Seus vídeos ficam com você:** gravação, IA, cortes e clipes são feitos no seu computador e nunca passam pelo nosso servidor.
- **Precisa de uma conta do AI Clipper** (18 anos ou mais), criada no próprio app. Ela guarda os seus registros em texto e as conexões feitas sem chaves.
- Português, English e Español. Tema escuro e claro.

| Revisão | Primeiros passos |
|---|---|
| ![Revisão](images/revisao.png) | ![Primeiros passos](images/primeiros-passos.png) |

Nomes e números de exemplo.

## Baixar e instalar

**[⬇ Baixar a última versão](https://github.com/Gabriel-Bastiani/ai-clipper-download/releases/latest)**

Na página que abrir, em **Assets**, baixe **só o arquivo `AI-Clipper-Setup-X.Y.Z.exe`**, abra e siga as telas. No fim, o AI Clipper abre na janela dele e pede para entrar na sua conta ou criar uma.

- Cada tela explica a escolha. O instalador detecta a sua máquina e recomenda a IA certa.
- Se o Windows avisar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo** (o instalador ainda não tem o certificado pago do Windows).
- Os outros arquivos da página não são para baixar: o `.zip` e o `latest.json` são usados pelas atualizações automáticas, e os "Source code" o GitHub cria sozinho em toda Release.

Opcional: depois de instalar, dá para abrir a pasta do AI Clipper no Claude ou em outra IA de código e pedir para ela ler o `GUIA-PARA-IA.md`, para ajudar na configuração.

**Requisitos:** Windows 10/11 64 bits. Placa NVIDIA recomendada (funciona sem, mais devagar). 20 a 60 GB livres em qualquer disco, conforme o modelo de IA, mais espaço para os vídeos.

## Atualizações (automáticas)

Você instala uma vez e não precisa baixar mais nada. Quando sai uma versão nova, ela chega sozinha:

1. Ao ligar, e a cada 6 horas com ele aberto, o AI Clipper confere aqui se há versão nova. Só precisa de internet: **não precisa de conta no GitHub** nem de nenhum programa a mais.
2. Se houver, ele baixa o pacote e confere a assinatura digital (só aceita versões publicadas pelo autor). Com ele aberto, o sininho avisa.
3. Na próxima vez que você ligar o AI Clipper (ou na hora, em **Sobre → Atualizar agora**), ele já abre na versão nova. Faz backup antes e, se algo falhar, volta sozinho para a versão anterior. Seus vídeos, dados, chaves e configurações não são tocados.

As novidades de cada versão ficam na tela **Sobre**. A atualização automática pode ser desligada em Configurar → Sistema.

## Privacidade e licença

Vídeos, clipes, modelos de IA e chaves ficam no seu computador. O servidor do AI Clipper guarda a sua conta, os seus registros em texto e as conexões feitas sem chaves, e recebe fatos públicos sobre os canais que você clipa e relatórios de erro (dá para desligar em Configurar). A IA na nuvem é opcional e vem desligada. Os detalhes estão na [Política de Privacidade](https://www.aiclipper.com.br/pt/privacy).

Hoje é grátis. Alguns recursos podem virar pagos no futuro, sempre com aviso antes: veja os [Termos de Uso](https://www.aiclipper.com.br/pt/terms#pricing). O uso é pessoal; não é permitido copiar, redistribuir, modificar ou fazer engenharia reversa: veja a [licença de uso](LICENSE.txt). Você é responsável por ter autorização para o conteúdo que corta e publica. Componentes de terceiros: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Este repositório só tem os arquivos de instalação; o código-fonte é privado.

---

### English

AI Clipper cuts live streams and videos into vertical clips with AI, right on your computer. You review and approve; it publishes to YouTube, TikTok, Instagram and Facebook. **[Download the latest version](https://github.com/Gabriel-Bastiani/ai-clipper-download/releases/latest)**: under Assets, download only `AI-Clipper-Setup-X.Y.Z.exe`, run it and follow the screens; the other files are for automatic updates (the app is available in English). Install once: new versions arrive and install automatically on start, verified by digital signature (no GitHub account needed). For now, TikTok posts made by the app are private; to post publicly, the app prepares everything and you post by hand.

Your videos, clips and keys stay on your computer. An AI Clipper account (18 or older) is required: the server keeps the account, your text records and the connections made without keys, and receives public facts about the channels you clip and error reports. See the [Privacy Policy](https://www.aiclipper.com.br/en/privacy).

Free today. Some features may become paid in the future, always with notice first: see the [Terms of Service](https://www.aiclipper.com.br/en/terms#pricing). Personal-use license, no redistribution or modification: see [LICENSE.txt](LICENSE.txt).

### Español

AI Clipper corta directos y vídeos en clips verticales con IA, directamente en tu ordenador. Tú revisas y apruebas; publica en YouTube, TikTok, Instagram y Facebook. **[Descarga la última versión](https://github.com/Gabriel-Bastiani/ai-clipper-download/releases/latest)**: en Assets, descarga solo `AI-Clipper-Setup-X.Y.Z.exe`, ábrelo y sigue las pantallas; los otros archivos son para las actualizaciones automáticas (la aplicación está en español). Instalas una vez: las versiones nuevas llegan y se instalan solas al iniciar, verificadas por firma digital (sin cuenta de GitHub). Por ahora, lo que la aplicación publica en TikTok sale en privado; para publicarlo en público, ella prepara todo y tú lo subes a mano.

Tus vídeos, clips y claves se quedan en tu ordenador. Se necesita una cuenta de AI Clipper (18 años o más): el servidor guarda la cuenta, tus registros en texto y las conexiones hechas sin claves, y recibe datos públicos sobre los canales que cortas e informes de error. Mira la [Política de Privacidad](https://www.aiclipper.com.br/es/privacy).

Hoy es gratis. Algunas funciones pueden pasar a ser de pago en el futuro, siempre con aviso previo: mira los [Términos de Servicio](https://www.aiclipper.com.br/es/terms#pricing). Licencia de uso personal, sin redistribución ni modificación: mira [LICENSE.txt](LICENSE.txt).
