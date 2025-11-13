## Laravel com Docker

Projeto Laravel 12 rodando com Docker (Laravel + MySQL)

## 🚀 Como rodar

1. Clone o repositório
```bash
git clone <seu-repositorio>
cd laravel
```

2. Copie o arquivo de ambiente
```bash
cp .env.example .env
```

3. Suba os containers
```bash
docker-compose up -d --build
```

4. Rode as migrations
```bash
docker-compose exec app php artisan migrate
```

5. Acesse a aplicação
```
http://localhost:8000
```

## 📦 Comandos úteis

```bash
# Ver logs
docker-compose logs -f app

# Rodar comandos artisan
docker-compose exec app php artisan <comando>

# Parar containers
docker-compose down

# Parar e remover volumes (apaga dados do banco)
docker-compose down -v
```

## 🗄️ Banco de dados

- **Host:** localhost (ou `mysql` dentro dos containers)
- **Porta:** 3307 (externa) / 3306 (interna entre containers)
- **Database:** teste_exercicio_backend
- **User:** teste
- **Password:** Teste@teste123

**Nota:** A porta externa é 3307 para evitar conflito com MySQL local.
