# Hub de Apps

Uma janelinha para Windows que reúne alguns apps pequenos num lugar só: você instala, abre e atualiza todos por ela.

**O que tem aqui**

| App | Para que serve |
|---|---|
| **Monitor de Passagens** | Vigia o site do Trem de Passageiros da Vale (EFVM) e avisa no celular quando abrir venda **e** tiver lugar. Não compra nada. |
| **Passagens Vale** | Preenche a compra de passagens até a escolha dos assentos. Você termina a compra. |
| **Despertador** | Alarme de hora em hora, no minuto que você escolher, com aviso no celular. |
| **Auto Clicker** | Repete teclas e cliques do mouse com intervalos que você define. |

---

## O que você precisa

- Windows 10 ou 11.
- Internet.
- **Google Chrome instalado** (o Monitor e o Passagens Vale usam o seu Chrome).
- Para receber aviso no celular: o app gratuito **ntfy** (Android e iPhone).

---

## Instalar o Hub (só uma vez)

1. Baixe o **[HubApps-colegas.zip](https://github.com/da6zin/HUBapps/raw/main/HubApps-colegas.zip)**.
2. Clique com o botão direito no arquivo → **Extrair tudo…** (não abra de dentro do zip).
3. Na pasta extraída, dê dois cliques em **INSTALAR.bat**.
4. O Hub é instalado e aparece na área de trabalho e no menu Iniciar. Abra por lá.
5. Na janela do Hub, clique em **↻ Atualizar**. Os apps aparecem na lista.
6. Clique em **Instalar** nos apps que você quiser e depois em **Abrir**.

> **O Windows avisou que o arquivo é perigoso?**
> Os programas não têm assinatura digital paga, então o Windows (SmartScreen) e alguns antivírus desconfiam. Se aparecer "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**. Instale só se você confia em quem te passou este link: o Hub executa os programas que baixa deste repositório.

### Atualizar
Quando sair uma versão nova, o Hub mostra uma faixa amarela no topo: **"⬆ app(s) com versão nova"**. Clique em **Atualizar todos**. Feche o app antes de atualizar.

### Desinstalar
Configurações do Windows → Aplicativos → **HubApps** → Desinstalar.

---

## ⚙ Configurações do Hub

O botão **⚙ Configurações** guarda, num lugar só, as preferências de todos os apps (por exemplo o seu e-mail e o seu telefone). Campos de senha ficam criptografados pelo Windows: só você, neste PC, consegue ler. **Depois de salvar, feche e abra o app** para ele pegar o valor novo.

---

## Segundo plano (bandeja do relógio)

- Ao fechar a janela do Hub ou de qualquer app, ele **só se esconde**: continua rodando e fica um ícone ao lado do relógio (se não aparecer, clique na setinha ^). **Clique no ícone** para abrir de novo.
- Para parar de verdade: no Hub, clique em **Parar de rodar** no cartão do app (ou use o menu do ícone na bandeja).
- No cartão aparece **● Rodando em segundo plano** com os botões Mostrar e Parar de rodar.
- **Iniciar com o Windows** (opcional): em ⚙ Configurações, marque "Abrir o Hub quando o Windows iniciar". Só o Hub abre sozinho (escondido na bandeja); os apps você liga quando quiser.
- Se aparecer erro de `pystray` ao empacotar, rode: `python -m pip install pystray pillow`.

## Cada app

### 🚆 Monitor de Passagens

Vigia o site da Vale a cada hora (você pode mudar) e **avisa no celular** quando um dia estiver liberado **e** com lugar. **Nunca compra nada.**

**Primeira vez**
1. Abra o Monitor pelo Hub.
2. Clique em **Entrar na conta**, faça o login no site da Vale na janela que abrir e **feche a janela**. O login fica salvo.
3. Marque as **origens**, os **destinos** e os **dias** (pode marcar vários: ele confere todas as combinações em fila).
4. Para o aviso no celular: instale o app **ntfy**, toque em **+** e assine o **topic** que aparece no Monitor (campo "Topic ntfy"). Clique em **Testar celular** para conferir que chegou.
5. Clique em **▶ Iniciar monitor**.

**Bom saber**
- O PC precisa estar ligado e a janela do Monitor aberta (pode minimizar).
- A barra verde **"VIGIANDO — o monitor NÃO parou"** mostra que está funcionando. Se ficar amarela (**PAROU**), escolha **Continuar** ou **Parar de vez**.
- **✖ Cancelar** interrompe a checagem que estiver em andamento.
- No Hub, o painel da Vale à direita mostra o resultado de cada pesquisa e as mensagens.
- Quem tem lugar aparece com **"TEM LUGAR!"**. Confira no site antes de contar com a vaga: o monitor lê só o carro que aparece na tela.

### 🎫 Passagens Vale

Preenche a compra no site da Vale até a escolha dos assentos. **Você** confere e termina.

**Antes de usar**
1. No Hub, **⚙ Configurações → Passagens Vale**: preencha o **seu e-mail** (o site exige) e o **telefone padrão** (só números, com DDD). Salve.
2. Abra o app. Na primeira vez ele cria o arquivo **passageiros.txt**. Clique em **Editar txt** e preencha **um passageiro por linha**:

   `nome ; cpf ; nascimento (dd/mm/aaaa) ; rg ; telefone`

   Telefone vazio usa o telefone padrão. RG vazio usa o CPF. Linhas começando com `#` são ignoradas.
3. Ao iniciar a compra, o app abre o Chrome. Na primeira vez, **faça o login no site da Vale** e deixe na tela inicial. O login fica salvo.
4. Depois de editar o `passageiros.txt`, clique no **↻** pequeno para recarregar a lista.

**Dicas**
- A tecla **F10** é o atalho do app. O botão **↻ Reiniciar** reabre tudo do zero (o login continua salvo).
- 🔒 O `passageiros.txt` fica **só no seu PC** e tem dados pessoais (CPF). Não envie para ninguém.

### ⏰ Despertador

Toca um alarme de hora em hora, no minuto que você escolher, e pode avisar o seu celular pelo **ntfy** (mesmo app do Monitor).

1. Em **Minuto do alarme**, escolha o minuto (00 a 59).
2. Para o celular: instale o ntfy, assine o seu tópico e digite o mesmo nome em **Tópico ntfy (celular)**. A opção **Insistir** manda 3 avisos até você parar.
3. Clique em **▶ Ativar alarme**. Use **⏸ Pausar alarme** para parar.

### 📝 Notas rápidas
Post-its na tela. Aperte **F1** em qualquer programa: aparece uma nota nova perto do mouse, por cima de tudo. Arraste pela faixa de cima, redimensione pelo canto, troque a cor (🎨) e fixe ou solte (📌). Fechar (✕ ou Esc) guarda a nota; a janela do app lista todas para reabrir, buscar ou apagar. **Comandos dentro da nota:** escreva e aperte Enter, e a linha é trocada pelo resultado. Exemplos: `/conta 10+2` vira `10+2 = 12` (também `20% de 150`, `200 + 10%`), `/hoje`, `/daqui 10 dias`, `/dias 25/12`, `/lembrar 15:30 ligar pro João` (a nota abre e pisca na hora), `/lista` (☐ itens; clique no ☐ para marcar), `/senha 16`, `/sorteio a, b, c`, `/extenso 1250`, `/reais 1250,50`. Digite `/ajuda` para ver todos. Se o F1 estiver em uso, escolha outra tecla na janela. Para o F1 funcionar sempre, marque em ⚙ Configurações "Ligar as Notas rápidas junto com o Hub".

### 📸 Capturas de tela
Aperte **F2**, arraste sobre a área que quer, e edite: seta, retângulo, elipse, linha, caneta, marca-texto, texto, **borrar** (para esconder dados) e **passos numerados**. **Enter** copia a imagem para colar (Ctrl+V) e guarda no histórico do app. Precisa do Pillow (`python -m pip install pillow`, o `criar_hub.bat` já cuida disso). Se usar a tecla PrintScreen, desligue a opção de usá-la para recortes nas configurações do Windows.

### 🖱️ Auto Clicker

Repete teclas e cliques do mouse com intervalos configuráveis.

- **F6** liga e desliga
- **F7** captura a posição do mouse
- **F8** fecha o app

Use com cuidado: ele clica de verdade onde o mouse estiver. Nunca use em jogos ou sites que proíbem automação.

---

## Problemas comuns

| O que aconteceu | O que fazer |
|---|---|
| "Não consegui acessar o catálogo (404)" no Hub | O catálogo ainda não foi publicado, ou o repositório mudou. Fale com quem te passou o link. |
| O app não abre ou o antivírus apagou | Libere a pasta `%LOCALAPPDATA%\HubApps` no antivírus e instale de novo. |
| "Feche o app antes de atualizar" | Feche o app (veja também na bandeja ao lado do relógio) e clique em Atualizar de novo. |
| O Monitor ou o Passagens Vale não abrem o site | Confirme que o **Google Chrome** está instalado e atualizado. |
| O aviso não chega no celular | Veja se o app **ntfy** está assinando exatamente o mesmo topic do Monitor e clique em **Testar celular**. |
| O Monitor pede login | Clique em **Entrar na conta**, faça login e feche a janela. |

---

## Segurança

- O Hub só baixa apps listados neste repositório e **confere a assinatura (sha256)** de cada arquivo antes de instalar.
- Mesmo assim, ele executa programas: **só use um repositório em que você confia**.
- Nada pessoal fica neste repositório. Suas senhas, e-mail e passageiros ficam só no seu PC.
