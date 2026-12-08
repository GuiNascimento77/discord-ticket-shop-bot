# Validação offline do bot

Com JDK 21 e Maven, na raiz do repositório:

```bash
mvn -B -ntp verify
java -jar target/discord-ticket-shop-bot.jar --demo
```

Depois que o Maven resolve as dependências, a demonstração não precisa de Discord nem lê credenciais para se conectar. Ela usa dados fictícios e SQLite em memória; o relatório final deve mostrar duas vendas confirmadas, um pedido cancelado e total de R$ 288,40. Se os testes falharem, olhe `target/surefire-reports/`. Se a demo falhar, rode o JAR separadamente para ver a saída.

A demonstração não verifica o OAuth, os intents, a hierarquia de cargos ou a visibilidade dos canais num servidor Discord. Para mudanças nessas partes, faça um teste manual em servidor de teste com o token mantido fora do Git. Não conceda `Administrator` só para contornar um erro de permissão.
