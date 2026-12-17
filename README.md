# NerdFluxo 2.0 + Hub Vértice — Vitrine Visual & Notas Técnicas

Diário visual de telas, interfaces e aprendizados técnicos do **NerdFluxo** — projeto pessoal desenvolvido em **Laravel 13**, **PHP 8.5**, **Tailwind CSS v4**, **Vite 8** e **SQLite (WAL)**, unindo portal editorial geek/tech com comunidades ao vivo, chat e chamadas WebRTC.

*(O código-fonte completo segue em repositório privado; este espaço reúne os prints das interfaces e notas de evolução técnica.)*

---

## 2026-12-16 — Hub de Comunidades Vértice (`/hub`)

![Hub de Comunidades NerdFluxo — interface em dark mode com comunidades ativas e criação de servidor](screenshots/2026-12-16-vertice-hub.png)

### O recurso na prática
No **Hub Vértice**, cada usuário acompanha as comunidades em que já participa separadas das salas disponíveis para explorar, pode pesquisar servidores por assunto e criar sua própria comunidade com canais padrão já configurados para texto, lousa e chamadas ao vivo.

### Detalhe técnico
- Cobertura de testes Feature com **PHPUnit 12** (`19 testes / 179 asserções`) garantindo proteção de rotas para visitantes, separação de comunidades ativas vs. disponíveis na view do Hub, entrada/saída de salas e redirecionamento seguro quando um slug não existe.
- Na criação de novos servidores (`POST /api/communities/create`), o backend já semeia os canais padrão, vincula o criador como administrador e deduplica o slug automaticamente (`clube-retro-dev` -> `clube-retro-dev-1`) para evitar colisões.
