# Validação offline do bot

Com JDK 21 e Maven, na raiz do repositório:

```bash
mvn -B -ntp verify
java -jar target/discord-ticket-shop-bot.jar --demo
```

Depois que o Maven resolve as dependências, a demonstração não precisa de Discord nem de token. Ela usa dados fictícios e SQLite em memória; o relatório final mostra um pedido confirmado e receita de R$ 144,20. Se os testes falharem, olhe `target/surefire-reports/`. Se a demo falhar, rode o JAR separadamente para ver a saída.

A demonstração não verifica OAuth, intents, hierarquia de cargos ou visibilidade dos canais num servidor Discord. Para mudanças nessas partes, faça um teste manual em servidor de teste com o token mantido fora do Git. Não conceda `Administrator` só para contornar um erro de permissão.
