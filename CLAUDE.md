# Instagram da Carolina Oliveira (@carolina.organizacao)

Este repositório traz 13 skills de Instagram (`skills/ig-*`). Estão ligadas em
`.claude/skills/` para que fiquem disponíveis em qualquer sessão aberta aqui
(`/ig-plan`, `/ig-reel`, `/ig-carousel`, `/ig-caption`, `/ig-story`, ...).

## Regras para usar as skills neste projeto

- **Escrever sempre em português de Portugal.** As skills estão escritas em
  inglês; a lógica aplica-se, o texto final é em PT-PT.
- **Voz:** onde uma skill diz `~/.claude/instagram/voice.md`, lê
  `instagram/voice.md` deste repositório.
- **Ficheiros que as skills escrevem** (`plan.md`, `swipe.md`, `log.md`): em vez
  de `~/.claude/instagram/`, que se perde quando a sessão acaba, usar
  `/mnt/project-files/instagram/` quando existir.
- **Ferramentas Python:** correm com `python3 -I skills/<skill>/<ficheiro>.py`.
  Testado em PT: `caption.py` acerta no corte aos 125 caracteres, no
  comprimento e no máximo de 5 hashtags, e `beats.py` acerta nos tempos. As
  verificações que dependem de palavras inglesas falham em PT (números por
  extenso como "cinco" e pedidos como "Comenta" não são reconhecidos), tal como
  `hookscore.py`, `humanize.py` e `detect.py`, que em PT só tiram travessões e
  caracteres invisíveis com fiabilidade. Tratar essas notas como indicativas.
- **Nada é publicado automaticamente.** As skills entregam texto pronto a copiar.
- **App Social Manager:** as skills leem os números, os melhores horários e a
  caixa de entrada da conta "Carolina Oliveira — Organização Profissional" pelo
  MCP, e o `/ig-plan` pode criar as ideias da semana na agenda depois de um
  "sim". Só ler e criar ideias: nunca publicar, editar nem apagar. As regras e
  as ferramentas estão em `instagram/social-manager.md`.
- Não falar de bebés de forma muito específica, exceto no tema do ebook.
- **Posts para vender os serviços:** usar o prompt em
  `instagram/prompt-posts-venda.md` (papel de especialista em vendas e
  posicionamento, dados da conta, ângulos, CTA de um toque e entregáveis).
