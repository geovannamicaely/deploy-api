# API de Upload e Download de Arquivos

API simples feita em Python com Flask que permite **enviar (upload)** arquivos para o servidor e **baixar (download)** esses arquivos depois, usando o nome do arquivo. Os envios são validados (tipo e tamanho) e registrados em um arquivo de log.

**Deploy (Render):** https://COLE-AQUI-O-LINK-DO-RENDER.onrender.com

> O plano gratuito do Render pode demorar cerca de 1 minuto no primeiro acesso. Além disso, arquivos enviados e dados do SQLite podem ser apagados quando o serviço reinicia.

## Tecnologias utilizadas

- Python 3
- Flask
- SQLite
- Gunicorn (servidor de produção)
- Render (hospedagem)
- GitHub (repositório)

## Estrutura do projeto

```
.
├── app.py
├── requirements.txt
├── .gitignore
├── controllers/
│   ├── upload_controller.py
│   └── download_controller.py
├── database/
│   └── db.py
├── models/
│   ├── upload_model.py
│   └── download_model.py
└── routes/
    ├── upload_route.py
    └── download_route.py
```

## Como executar localmente

1. Clone o repositório e entre na pasta:

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO
```

2. (Opcional) Crie e ative um ambiente virtual:

```bash
python -m venv venv
venv\Scripts\activate
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Rode a API:

```bash
python app.py
```

A API ficará disponível em `http://127.0.0.1:5000`.

## Regras de upload

- Campo do formulário: `file`
- Tipos permitidos: `png`, `jpg`, `jpeg`, `gif`, `pdf`, `txt`
- Tamanho máximo: **30 KB**

## Rotas disponíveis

### POST `/uploads/upload`

Envia um arquivo para o servidor. O arquivo deve ser enviado como `multipart/form-data` no campo `file`.

**Exemplo de requisição (curl):**

```bash
curl -X POST -F "file=@exemplo.txt" http://127.0.0.1:5000/uploads/upload
```

No Postman ou Insomnia: método **POST**, aba **Body**, tipo **form-data**, chave `file` (tipo File) e escolha o arquivo.

**Resposta de sucesso (200):**

```json
{
  "mensagem": "Arquivo salvo com sucesso!",
  "arquivo": "exemplo.txt"
}
```

**Respostas de erro (400):**

Nenhum arquivo enviado:

```json
{ "erro": "Nenhum arquivo enviado" }
```

Nome do arquivo vazio:

```json
{ "erro": "Nome do arquivo vazio" }
```

Arquivo maior que o limite:

```json
{ "erro": "Arquivo excede o tamanho máximo permitido (15 KB)" }
```

Tipo de arquivo não permitido:

```json
{
  "erro": "Tipo de arquivo não permitido!",
  "tipos_permitidos": ["png", "jpg", "jpeg", "gif", "pdf", "txt"]
}
```

### GET `/downloads/download/<filename>`

Baixa um arquivo que já foi enviado, usando o nome dele.

**Exemplo de requisição:**

```bash
curl -O http://127.0.0.1:5000/downloads/download/exemplo.txt
```

Ou abra no navegador: `http://127.0.0.1:5000/downloads/download/exemplo.txt`

**Resposta de sucesso (200):** o arquivo é baixado como anexo.

**Resposta quando o arquivo não existe (404):** o servidor retorna erro 404 (arquivo não encontrado).

## Exemplo de uso no deploy

1. Envie um arquivo:

```bash
curl -X POST -F "file=@exemplo.txt" https://COLE-AQUI-O-LINK-DO-RENDER.onrender.com/uploads/upload
```

2. Baixe o mesmo arquivo:

```bash
curl -O https://COLE-AQUI-O-LINK-DO-RENDER.onrender.com/downloads/download/exemplo.txt
```

## Configuração de deploy no Render

- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `gunicorn app:app`

## Logs

Os envios (sucesso e falha) são registrados no arquivo `uploads.log`, com data, hora, nome do arquivo e IP de origem.
