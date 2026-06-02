#!/bin/bash
echo "=========================================="
echo " sistema de monitoramento do soc - gabriel"
echo ""
echo "--> tempo de atividade do sistema (uptime):"
uptime

echo ""
echo "--> uso da memoria ram no momento:"
free -h

echo ""
echo "--> espaço em disco rigido (armazenamento):"
df -h /

Como Executar o Projeto
   nano monitoramento.sh
  
Cole o código acima dentro do arquivo, salve e saia.

Dê a permissão de execução:
chmod +x monitoramento.sh

Execute o script:
./monitoramento.sh
