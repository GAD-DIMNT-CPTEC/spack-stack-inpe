Este fluxograma apresenta a preparação do ambiente Linux no HPC JACI e o
processo de instalação do spack-stack.

O spack-stack é uma infraestrutura de gerenciamento de pacotes e
dependências usada para instalar, configurar e manter as dezenas de
bibliotecas de software necessárias para compilar e executar o sistema
de assimilação de dados JEDI (Joint Effort for Data assimilation
Integration).

Ele funciona como uma camada de configuração e extensão construída sobre
o Spack (um gerenciador de pacotes voltado para computação de alto desempenho).

O projeto é fruto de uma colaboração entre o JCSDA, a NOAA e outras agências de
previsão meteorológica.

**Por que ele existe no ecossistema JEDI?**

O JEDI é um sistema complexo de assimilação de dados que acopla
observações (como dados de satélites) a diversos modelos do sistema
terrestre (como FV3, MPAS, GEOS e UFS). Para funcionar, ele exige
dezenas de bibliotecas externas (para entrada/saída de arquivos, álgebra
linear, MPI, Python, operadores de observação, etc.) com versões
estritamente compatíveis entre si.

Antes do spack-stack, configurar esse ambiente manualmente ou manter
pilhas de software separadas para cada supercomputador (HPC) ou modelo
levava semanas ou meses.

**Principais funções e vantagens**

• Padronização multiplataforma. Garante que o mesmo conjunto de
bibliotecas e compiladores funcione de maneira idêntica em
supercomputadores (HPCs), na nuvem ou em computadores pessoais (Linux e
macOS).

• Geração automática de módulos. Após compilar as dependências, ele cria
automaticamente os environment modules (como Lmod ou tcl/tk). Com isso,
o usuário precisa apenas rodar comandos como "module load
\<arquivo_de_módulo\>" para deixar o terminal pronto para compilar o
código-fonte do JEDI.

• Reprodutibilidade e unificação. Evita conflitos de versão entre
pacotes e permite que diferentes sistemas --- como o JEDI e o Unified
Forecast System (UFS) --- compartilhem exatamente a mesma base de
bibliotecas instalada na máquina.

• Perfis pré-configurados (templates). Oferece receitas prontas (como os
templates skylab-dev ou unified-dev) que instalam apenas os pacotes
exigidos para o tipo de experimento ou modelo que o pesquisador vai
rodar.

**Em resumo:** o spack-stack não é o código do JEDI em si, mas sim a
fundação que prepara todo o terreno de bibliotecas e compiladores para
que você consiga compilar e rodar os repositórios do JEDI sem dores de
cabeça com dependências. Para detalhes técnicos de instalação, você pode
consultar a documentação oficial do spack-stack em
<https://spack-stack.readthedocs.io/en/latest/>.
