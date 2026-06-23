#Fazt-server

Uma distribuição Linux minimalista, baseada em Fedora, otimizada para performance máxima.
O que é?

O Fazt-server é um projeto de sistema operacional customizado, construído sobre a fundação robusta do Fedora. Diferente de outras distros que vêm carregadas de softwares inúteis ("bloatware"), o Fazt-server foca em entregar apenas o essencial para quem precisa de um ambiente de servidor estável com uma interface gráfica leve e ágil.
O que foi adicionado (Changelog Técnico)

Diferente da versão anterior, esta versão focou em otimização de baixo nível:

    Base: Fedora Linux (versão customizada via Image Builder).

    Ambiente Gráfico: XFCE, escolhido pela sua extrema leveza e estabilidade, garantindo que o sistema consuma o mínimo possível de RAM e CPU.

    Kernel Tweaks: Aplicação de argumentos de kernel focados em performance (mitigations=off) para reduzir latência e overhead de processamento.

    Remoção de Bloat: Exclusão de pacotes desnecessários de sistema e serviços de telemetria, mantendo apenas o necessário para operações de servidor e desenvolvimento.

    Foco no Desenvolvedor: Pré-configurado para facilitar a compilação de kernels, automação via scripts e gerenciamento remoto.

Por que usar?

    Leveza: Ideal para notebooks mais antigos (como o meu Dell Inspiron 3442) e servidores que precisam de rapidez.

    Customizável: Você controla cada pacote que entra no sistema.

    Estabilidade Fedora: Toda a segurança e as atualizações de pacotes do ecossistema Fedora, mas com o seu toque pessoal.
