---
status: accepted
---

# Dashboard público, sem senha, para uso como portfólio

## Contexto

A ADR [0037](0037-dashboard-exige-senha-no-proprio-app.md) colocou uma senha compartilhada (`APP_PASSWORD`) no próprio
app, porque a restrição de visualizadores do Streamlit Community Cloud não protegia o caminho interno `/~/+/`. O
dashboard passou a ser usado como portfólio: quem avalia o trabalho precisa abrir a URL e ver as telas sem pedir uma
senha a ninguém.

## Decisão

1. **O app não pede senha.** `dashboard/core/acesso.py` e a chamada `exigir_acesso()` em `dashboard/app.py` foram
   removidos, junto com os testes do portão. A variável `APP_PASSWORD` deixa de existir.
2. **O app é público no Streamlit Cloud** (*Share* > público). Isso **substitui a ADR 0037** e revisa a ADR
   [0036](0036-dashboard-no-streamlit-cloud-com-silver-e-gold-baixados-do-hugging-face.md) no ponto "o app deve ser
   restrito a visualizadores autorizados".

## Consequências

- **Dado de terceiros fica visível a qualquer visitante.** O dashboard mostra textos de comentários e métricas de UGC
  de terceiros, e o popup de comentários exibe o texto original, que pode conter `@usuario` de cidadãos (limite
  registrado na ADR [0038](0038-correcoes-da-auditoria-rotulos-amostra-minima-e-privacidade.md)). O autor aceitou esse
  risco ao abrir o app; minimizar ou mascarar esses textos fica como trabalho futuro.
- **O dataset do Hugging Face continua privado.** `HF_TOKEN` e `HF_DATASET_REPO` seguem nos Secrets. Com o app
  público, vale ainda mais a recomendação da ADR 0036: token só de leitura e, de preferência, um dataset só do
  dashboard (`HF_DATASET_REPO_PUBLICACAO`), para o app nunca alcançar a Bronze.
- O Secret `APP_PASSWORD` do app publicado pode ser apagado; ele não é mais lido.
- Para voltar a restringir o acesso, o caminho é reverter esta ADR ou usar `st.login` (OIDC), por pessoa.
