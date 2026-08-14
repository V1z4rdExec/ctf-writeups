# Estudo de Caso: Extensão Arbitrária de Trial via Timestamp Controlado pelo Cliente

![Severidade](https://img.shields.io/badge/Severidade-Alta-F2685A?style=flat-square&labelColor=0A0F17)
![Classe](https://img.shields.io/badge/Business_Logic-External_Parameter_Control-35E0C9?style=flat-square&labelColor=0A0F17)
![CWE](https://img.shields.io/badge/CWE--472-Assumed--Immutable_Parameter-F5B84E?style=flat-square&labelColor=0A0F17)

> **Aviso:** estudo de caso educacional. Todos os dados que identificam o alvo (nome, domínio,
> produto e endpoints reais) foram removidos ou substituídos por valores genéricos. Nenhuma
> informação que identifique o programa é divulgada.

| | |
|---|---|
| **Classe** | Business Logic Flaw |
| **Subtipo** | External Control of Assumed-Immutable Parameter |
| **CWE** | CWE-472 · CWE-602 (Client-Side Enforcement of Server-Side Security) |
| **Contexto** | Plataforma SaaS com planos por assinatura e trial de recursos premium |
| **Severidade estimada** | Alta |

---

## O cenário

Uma plataforma SaaS oferecia recursos premium mediante assinatura paga, com a opção de um
**trial gratuito de 14 dias** para experimentar funcionalidades exclusivas de um plano superior.

A ativação do trial era feita por uma requisição do tipo:

```http
POST /api/trials/v1/start?trialId=<id>&endDate=<timestamp>&portalId=<id_do_usuario>
```

---

## O raciocínio

A suposição implícita do desenvolvedor era: *"a data de expiração do trial é definida pelo
nosso sistema e não pode ser alterada pelo usuário."*

Ao interceptar a requisição de ativação, percebi que a data de término (`endDate`) vinha como
um **timestamp Unix em milissegundos, enviado pelo próprio cliente** — e não calculado e
fixado no servidor. Isso levantou a hipótese imediata: se o valor chega do cliente, o cliente
pode alterá-lo. A pergunta passou a ser apenas *"o servidor valida esse timestamp, ou confia
nele?"*.

---

## A exploração

Fluxo, em termos genéricos:

1. Criar uma conta e iniciar o processo de trial de 14 dias.
2. Interceptar a requisição `POST` de ativação em um proxy (ex.: Burp Suite).
3. Localizar o parâmetro `endDate`, um timestamp em milissegundos controlado pelo cliente.

```
# Valor original (~14 dias de trial)
endDate=1750767994508

# Valor manipulado (~141 dias de trial)
endDate=1761812170000
```

4. Reenviar a requisição com o timestamp estendido.

O servidor **aceitou o valor arbitrário sem validação**, habilitando o acesso aos recursos
premium pelo período estendido definido pelo atacante.

---

## Impacto

- Extensão arbitrária (potencialmente indefinida) do período de trial.
- Acesso de longo prazo a recursos pagos sem a devida autorização/pagamento.
- Abuso de assinatura, com perda financeira direta para o provedor.

A falha compromete todo o modelo de trial: o controle de "por quanto tempo" o acesso é
concedido estava do lado errado da fronteira de confiança.

---

## Correção recomendada

- **Nunca** confiar em datas/prazos de expiração enviados pelo cliente.
- Calcular e fixar o `endDate` **no servidor**, no momento da ativação (ex.: `now + 14 dias`),
  ignorando qualquer valor de expiração recebido na requisição.
- Validar no backend que a duração concedida corresponde exatamente à política do plano.
- Aplicar o princípio geral: parâmetros que definem regras de negócio (preço, prazo, limite)
  devem ser **impostos pelo servidor**, nunca aceitos do cliente.

---

## Aprendizado

Falhas de lógica de negócio não aparecem em scanners automatizados — elas exigem entender o
*fluxo* da aplicação e questionar onde a confiança do sistema está mal posicionada. Aqui, o
sinal foi um dado sensível (a data de expiração) trafegando sob controle do cliente. Sempre
que um parâmetro que **deveria ser imutável** chega do lado do usuário, vale testar se o
servidor o revalida — com frequência, não revalida.

---

<sub>Estudo de caso anonimizado por (V1z4rdExec) · sem divulgação de alvo real · fins educacionais.</sub>
