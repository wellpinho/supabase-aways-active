# 🔄 Supabase Always Active

![alt text](./assets/keep-alive-supabase.png)

Mantenha seu banco de dados Supabase sempre ativo usando GitHub Actions, evitando que entre em modo de hibernação (pausa automática) no plano gratuito.

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Como Funciona](#como-funciona)
- [Pré-requisitos](#pré-requisitos)
- [Configuração Passo a Passo](#configuração-passo-a-passo)
  - [1. Configurar o Supabase](#1-configurar-o-supabase)
  - [2. Configurar o GitHub Actions](#2-configurar-o-github-actions)
  - [3. Configurar Secrets (Opcional)](#3-configurar-secrets-opcional)
- [Testando a Configuração](#testando-a-configuração)
- [Personalização](#personalização)
- [Troubleshooting](#troubleshooting)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

## 📖 Sobre o Projeto

O Supabase, no plano gratuito, pausa automaticamente os bancos de dados que ficam inativos por 7 dias. Este projeto utiliza GitHub Actions para fazer requisições diárias automatizadas, mantendo seu banco de dados sempre ativo.

**Benefícios:**

- ✅ Evita pausas automáticas do banco de dados
- ✅ Gratuito (usando GitHub Actions)
- ✅ Fácil de configurar
- ✅ Execução automática diária

## ⚙️ Como Funciona

O GitHub Actions executa um workflow diariamente que faz uma requisição HTTP para uma rota da sua aplicação que interage com o Supabase. Isso mantém o banco de dados ativo e evita a hibernação.

**Fluxo:**

1. GitHub Actions executa o workflow no horário agendado (cron)
2. Faz uma requisição HTTP para sua aplicação
3. A aplicação executa uma query no Supabase
4. O banco permanece ativo

## 🔧 Pré-requisitos

Antes de começar, você precisa ter:

- [ ] Conta no [Supabase](https://supabase.com/)
- [ ] Projeto criado no Supabase
- [ ] Repositório no GitHub
- [ ] Uma aplicação web (frontend ou backend) hospedada que se conecte ao Supabase

**OU**

- [ ] Conhecimento básico de como fazer requisições diretas para a API REST do Supabase

## 🚀 Configuração Passo a Passo

### 1. Configurar o Supabase

#### 1.1. Obter as Credenciais do Supabase

1. Acesse seu projeto no [Supabase Dashboard](https://app.supabase.com/)
2. Vá em **Settings** (Configurações) → **API**
3. Anote as seguintes informações:
   - **Project URL**: `https://seu-projeto.supabase.co`
   - **anon public key**: Chave pública para autenticação

#### 1.2. Criar uma Tabela de Teste (Opcional)

Se você não tem uma aplicação ainda, pode criar uma tabela simples para testar:

```sql
-- Crie uma tabela de ping
CREATE TABLE ping (
  id SERIAL PRIMARY KEY,
  timestamp TIMESTAMP DEFAULT NOW()
);

-- Insira um registro inicial
INSERT INTO ping (timestamp) VALUES (NOW());
```

### 2. Configurar o GitHub Actions

#### 2.1. Estrutura de Pastas

Crie a seguinte estrutura no seu repositório:

```
seu-repositorio/
├── .github/
│   └── workflows/
│       └── keep-supabase-alive.yml
└── README.md
```

#### 2.2. Copiar o Template do Workflow

1. Copie o conteúdo da pasta `YOUR-PROJECT/.github/workflows/` para o seu repositório
2. Ou crie manualmente o arquivo `.github/workflows/keep-supabase-alive.yml`

#### 2.3. Editar o Workflow

Abra o arquivo `.github/workflows/keep-supabase-alive.yml` e edite as seguintes linhas:

**Opção A - Se você tem uma aplicação web:**

```yaml
# Linha 32: Substitua pela URL da sua aplicação
"https://YOUR-APP-NAME.com.br/"
# Por exemplo:
"https://minha-app.vercel.app/"
```

**Opção B - Se você quer fazer requisição direta ao Supabase:**

```yaml
- name: Ping Database (via Supabase API)
  run: |
    echo "🔄 Fazendo query no banco de dados..."

    # Faz requisição direta para a API REST do Supabase
    http_code=$(curl -s -o /dev/null -w "%{http_code}" \
      -H "apikey: ${{ secrets.SUPABASE_ANON_KEY }}" \
      -H "Authorization: Bearer ${{ secrets.SUPABASE_ANON_KEY }}" \
      "${{ secrets.SUPABASE_URL }}/rest/v1/ping?select=*&limit=1")

    echo "📡 Status HTTP: $http_code"

    if [ "$http_code" = "200" ]; then
      echo "✅ Query executada com sucesso! Banco Supabase mantido ativo."
      exit 0
    else
      echo "❌ Erro na requisição. Status: $http_code"
      exit 1
    fi
```

#### 2.4. Ajustar o Horário de Execução

Por padrão, o workflow executa às 12:00 UTC (9h BRT). Para alterar:

```yaml
schedule:
  - cron: "0 12 * * *" # 12:00 UTC
  # Exemplos:
  # - cron: "0 */6 * * *"   # A cada 6 horas
  # - cron: "0 0 * * *"     # Meia-noite UTC
  # - cron: "30 14 * * *"   # 14:30 UTC
```

**Formato do Cron:**

```
* * * * *
│ │ │ │ │
│ │ │ │ └── Dia da semana (0-6, 0 = Domingo)
│ │ │ └──── Mês (1-12)
│ │ └────── Dia do mês (1-31)
│ └──────── Hora (0-23)
└────────── Minuto (0-59)
```

### 3. Configurar Secrets (Opcional)

Se você escolheu fazer requisições diretas ao Supabase (Opção B), precisa configurar os secrets:

1. Vá no seu repositório do GitHub
2. Acesse **Settings** → **Secrets and variables** → **Actions**
   ![alt text](./assets/image.png)
3. Clique em **New repository secret**
   ![alt text](./assets/image-1.png)
4. Adicione os seguintes secrets:

| Nome                | Valor              | Exemplo                        |
| ------------------- | ------------------ | ------------------------------ |
| `SUPABASE_URL`      | URL do seu projeto | `https://abcdefgh.supabase.co` |
| `SUPABASE_ANON_KEY` | Anon public key    | `eyJhbGc...`                   |

## Encontrando os itens no supabase.

1. Acesse seu banco do supabase e procure por este icone:

![alt text](./assets/image-2.png)

Clicando nele vai mostra a url que você usará para conectar no banco.

2. Para criar a secret SUPABASE_ANON_KEY você encontra ela no supabase em ordem conforme as imagens:

![alt text](./assets/image-3.png)

![alt text](./assets/image-4.png)

![alt text](./assets/image-5.png)

![alt text](./assets/image-6.png)

## ✅ Testando a Configuração

### Teste Manual

1. Vá no seu repositório do GitHub
2. Acesse **Actions**

![alt text](./assets/image-7.png)

3. Selecione o workflow **Keep Supabase Alive**

![alt text](./assets/image-8.png)

4. Clique em **Run workflow** → **Run workflow**

![alt text](./assets/image-9.png)

5. Aguarde a execução e verifique os logs

![alt text](./assets/image-10.png)

### Verificar Logs

Nos logs, você deve ver:

```
🔄 Fazendo query no banco de dados...
📡 Status HTTP: 200
✅ Query executada com sucesso! Banco Supabase mantido ativo.
```

### Verificar Execuções Automáticas

- As execuções aparecerão na aba **Actions** do seu repositório
- Você receberá emails se houver falhas (configurável nas notificações do GitHub)

## 🎨 Personalização

### Múltiplas Requisições

Para fazer requisições em diferentes endpoints:

```yaml
- name: Ping Multiple Endpoints
  run: |
    endpoints=(
      "https://minha-app.com/api/users"
      "https://minha-app.com/api/posts"
      "https://minha-app.com/api/health"
    )

    for endpoint in "${endpoints[@]}"; do
      echo "Pingando: $endpoint"
      curl -s "$endpoint" > /dev/null
    done
```

### Adicionar Notificações

Para receber notificações no Discord/Slack quando houver problemas:

```yaml
- name: Notify on Failure
  if: failure()
  run: |
    curl -X POST ${{ secrets.DISCORD_WEBHOOK_URL }} \
      -H "Content-Type: application/json" \
      -d '{"content": "❌ Falha ao manter Supabase ativo!"}'
```

### Executar em Múltiplos Horários

```yaml
on:
  schedule:
    - cron: "0 6 * * *" # 06:00 UTC
    - cron: "0 12 * * *" # 12:00 UTC
    - cron: "0 18 * * *" # 18:00 UTC
```

## 🔍 Troubleshooting

### Problema: Workflow não está executando

**Soluções:**

- Verifique se o repositório não está em modo privado sem GitHub Actions habilitado
- Confirme que o arquivo está em `.github/workflows/`
- Verifique a sintaxe YAML no arquivo (sem erros de indentação)

### Problema: Status HTTP diferente de 200

**Soluções:**

- Verifique se a URL está correta
- Confirme que a aplicação está online
- Teste a URL manualmente no navegador
- Verifique os logs da sua aplicação

### Problema: Erro de autenticação no Supabase

**Soluções:**

- Verifique se os secrets estão configurados corretamente
- Confirme que está usando a `anon key` e não a `service_role key`
- Verifique as políticas de RLS (Row Level Security) no Supabase

### Problema: Banco ainda pausou

**Soluções:**

- Aumente a frequência das execuções (ex: a cada 6 horas)
- Verifique se as execuções estão realmente acontecendo na aba Actions
- Confirme que a requisição está realmente atingindo o banco de dados

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer um Fork do projeto
2. Criar uma Branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a Branch (`git push origin feature/MinhaFeature`)
5. Abrir um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

**Criado por Wellington Pinho** - [Portfolio](https://portfolio-nextjs-v2-pi.vercel.app/)
**Linkedin** - [](https://www.linkedin.com/in/wellpinho/)

Se este projeto te ajudou, considere fazer uma contribuição: [PayPal](https://www.paypal.com/donate/?hosted_button_id=NRBUMHA46XWZ4)

Nos vemos por ai ;)

---

### 📚 Recursos Adicionais

- [Documentação do Supabase](https://supabase.com/docs)
- [Documentação do GitHub Actions](https://docs.github.com/en/actions)
- [Crontab Guru - Gerador de Expressões Cron](https://crontab.guru/)
- [Supabase REST API](https://supabase.com/docs/guides/api)
