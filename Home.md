# Utilização do sistema
- O sistema pode ser acessado através da URL: [http://bit.ly/issues-monitoring](http://bit.ly/issues-monitoring)
## Decisões de Branching
### Branches
- Uma branch por requisito (implementação inicial e testes locais)
- Development (merge dos requisitos para teste de integração)
- Master (merge ao final de cada release, já testada e funcionando)

### Responsáveis pelo merge:
- Merge de um requisito na dev feito pelo responsável do módulo em questão
(Arduino: Eduardo; Parser: Paulo; Servidor: Yago; Web: Carlos Eduardo)
- Merge da dev na master feito pelo responsável do Servidor (por ter mais familiaridade com o código), com auxílio dos responsáveis de cada outro módulo