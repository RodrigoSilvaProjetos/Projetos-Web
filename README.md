# Rocha Advogados — Landing Page

Landing page institucional responsiva para o escritório Rocha Advogados, desenvolvida com HTML5, CSS3 e JavaScript puro.

## 1. Visão geral

O site apresenta o escritório, suas áreas de atuação, os profissionais identificados nas fotografias fornecidas e os canais de contato. Os botões de contato direcionam o visitante ao WhatsApp.

### Recursos

- Layout responsivo para celulares, tablets, notebooks e desktops.
- Compatibilidade com navegadores modernos (Chrome, Edge, Firefox e Safari).
- Menu de navegação adaptado para dispositivos móveis.
- Links de WhatsApp para os dois números informados na fachada.
- Links para o perfil do Instagram informado na imagem.
- Estrutura sem frameworks ou bibliotecas JavaScript obrigatórias.
- Boas práticas básicas de acessibilidade, incluindo textos alternativos/aria-labels, foco e link para pular ao conteúdo.
- Metadados básicos para compartilhamento e mecanismos de busca.

## 2. Tecnologias

- **HTML5:** estrutura e conteúdo.
- **CSS3:** identidade visual, layout, animações leves e media queries.
- **JavaScript:** menu mobile e atualização automática do ano no rodapé.

Não é necessário instalar Node.js, npm ou qualquer dependência para executar esta versão.

## 3. Estrutura de pastas

```text
rocha-advogados-site/
├── index.html     # Estrutura e conteúdo da página
├── styles.css     # Estilos, cores e responsividade
├── script.js      # Interações do menu e ano do rodapé
└── README.md      # Documentação do projeto
```

## 4. Como executar localmente

### Opção A — abrir diretamente

1. Extraia os arquivos do projeto.
2. Abra a pasta `rocha-advogados-site`.
3. Dê dois cliques no arquivo `index.html`.
4. O navegador abrirá o site.

### Opção B — usar o Live Server no VS Code

1. Abra a pasta do projeto no Visual Studio Code.
2. Instale a extensão **Live Server**, caso ainda não tenha.
3. Clique com o botão direito em `index.html`.
4. Selecione **Open with Live Server**.

O Live Server é opcional e serve apenas para facilitar o desenvolvimento.

## 5. Dados de contato utilizados

Os dados abaixo foram transcritos das fotografias enviadas. Confirme todos eles com o escritório antes de publicar:

| Informação | Dado utilizado |
|---|---|
| Escritório | Rocha Advogados |
| Telefone/WhatsApp 1 | (15) 99793-9761 |
| Telefone/WhatsApp 2 | (15) 99737-6979 |
| Instagram | @rocha.advs |
| Profissional 1 | João Francisco da Rocha Neto — OAB/SP 374.660 |
| Profissional 2 | Andressa Hilário Monteiro Rocha — OAB/SP 392.310 |
| Áreas | Trabalhista, Previdenciário, Cível e Imobiliário |

**Atenção:** a leitura do Instagram, da grafia dos nomes e dos números da OAB nas imagens pode conter imprecisões. Revise esses dados antes de colocar o site no ar.

## 6. Como alterar os dados

### Alterar números do WhatsApp

No arquivo `index.html`, procure pelos endereços `https://wa.me/5515997939761` e `https://wa.me/5515997376979`.

O formato do link é `https://wa.me/55DDDNÚMERO`, sem espaços, parênteses ou hífen. Atualize todas as ocorrências para que os botões e links usem o número correto.

### Alterar Instagram

No `index.html`, procure por `https://www.instagram.com/rocha.advs/` e substitua pelo endereço correto do perfil.

### Alterar textos, nomes e OAB

Os textos ficam diretamente no arquivo `index.html`. Pesquise pelo nome ou trecho que deseja editar.

### Alterar cores

As cores principais estão no início de `styles.css`, dentro de `:root`:

```css
:root {
  --brown: #6b4533;
  --brown-dark: #3c2a22;
  --ink: #24251f;
  --moss: #454b3b;
  --moss-light: #68705a;
  --cream: #f3f0e9;
  --gold: #c4a77b;
}
```

Altere os valores hexadecimais para personalizar a identidade visual.

## 7. Publicação

O projeto é estático e pode ser publicado em serviços de hospedagem de sites estáticos, como:

- **Vercel:** importe o repositório Git e mantenha as configurações de build vazias; a pasta raiz é a própria pasta do projeto.
- **GitHub Pages:** envie os arquivos para um repositório e habilite Pages nas configurações, selecionando a branch e a pasta raiz.
- **Netlify:** arraste a pasta do projeto para a área de deploy ou conecte o repositório.

Não há comando de build. O arquivo inicial é `index.html`.

## 8. Sobre o back-end e os formulários

Esta entrega é uma landing page institucional. Ela não possui banco de dados, painel administrativo ou servidor de back-end porque os recursos solicitados (apresentação e encaminhamento para WhatsApp) funcionam diretamente no navegador.

Os botões abrem uma conversa no WhatsApp; o site não recebe nem armazena mensagens, documentos ou dados pessoais. Se futuramente o escritório precisar de formulário com envio de solicitações, gestão de leads, agendamento ou área restrita, será necessário implementar um back-end com validação, proteção de dados, controle de acesso e política de privacidade.

## 9. Checklist antes de publicar

- [ ] Confirmar os dois números de WhatsApp.
- [ ] Confirmar o endereço do Instagram.
- [ ] Confirmar a grafia dos nomes e números de OAB.
- [ ] Revisar os textos e as áreas de atuação com os advogados responsáveis.
- [ ] Adicionar endereço físico e horário de atendimento, caso o escritório queira divulgá-los.
- [ ] Validar a página em celulares e nos navegadores utilizados pelo público.
- [ ] Revisar as informações legais e de privacidade antes de incluir formulários ou coleta de dados.

---

Desenvolvido como página institucional estática para Rocha Advogados.
