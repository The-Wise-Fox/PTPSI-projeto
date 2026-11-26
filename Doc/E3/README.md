Este diretório contém a entrega da fase E3 do projeto, referente à modelação, criação e povoamento da base de dados.

## Estrutura da Pasta

*   `README.md` - Este ficheiro com as instruções de instalação e recriação.
*   `diagrama-er.pdf` - Diagrama Entidade-Relação exportado da ferramenta de modelação.
*   `modelo-logico.pdf` - Modelo lógico com tabelas, chaves primárias, estrangeiras e tipos de dados.
*   `script.sql` - Script SQL que cria a base de dados e todas as tabelas (com as respetivas restrições) e que insere os dados de teste (utilizadores, serviços, locais, agendas e agenda_servico).
*   `justificacao.md` - Justificação das escolhas de normalização e do sistema de gestão de base de dados.
*   `riscos.md` - Plano de recursos, riscos e próximos passos atualizado.

*(Nota: Se o grupo optou por um único ficheiro `script.sql`, este cria as tabelas, insere os dados e cria as views de uma só vez).*

## Pré-requisitos

Para recriar a base de dados noutra máquina, é necessário ter instalado:
*   MySQL Community Server (Versão recomendada: 8.0 ou superior).
*   (Opcional) MySQL Workbench, DBeaver ou phpMyAdmin (via XAMPP) para uma interface gráfica.

## Como recriar a base de dados (Passo a passo)

A recriação deve ser feita pela ordem exata descrita abaixo. O script `script.sql` cria tudo de raiz (incluindo o `DROP DATABASE IF EXISTS` e `CREATE DATABASE`), pelo que pode ser executado num servidor MySQL vazio.
