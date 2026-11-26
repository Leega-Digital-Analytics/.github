# Política de segurança

## Como reportar
Encontrou uma vulnerabilidade, uma credencial exposta ou dado de cliente num repositório da organização? Fale com a tech lead da BU, em conversa direta, pelo canal interno do time. Não abra issue pública nem descreva o problema em pull request.

Ao reportar, informe o repositório e o arquivo (e a linha, se souber). **Não cole o valor do segredo** na mensagem.

## O que acontece depois
1. A tech lead confirma o recebimento e avalia o impacto.
2. Se houver credencial exposta, ela é trocada (rotacionada) primeiro. Apagar o arquivo não resolve, porque o histórico do Git preserva o conteúdo.
3. A correção entra por pull request, e o incidente é registrado como aprendizado, sem culpa.
