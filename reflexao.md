# Reflexão

1) Stubs e skeletons

Eu achei bem claro, ao rodar o exercício `t2_stub_manual/stub_manual.py`, como o stub e o skeleton funcionam. Basicamente, o stub monta o JSON e envia, e o skeleton lê, desserializa e chama a função da tabela `REGISTRO`. Isso mostrou claramente que os frameworks geram esses componentes porque sem eles a gente teria que cuidar de detalhes de socket, tamanho de mensagem e tratamento de erros.

2) REST não é RPC

Na prática, vi a diferença quando comparei `t1_xmlrpc/cliente_xmlrpc.py` com `t3_rest/servidor_rest.py`. O XML-RPC deixa a chamada parecida com uma função local (tipo `proxy.calcular('soma', 7, 3)`), enquanto no REST a ideia é manipular recursos (como `POST /produtos`, `GET /produtos/1`). Pra mim, RPC é mais ação, enquanto o REST força a pensar em recursos e representações.

3) Evolução de contrato

O `.proto` em `t4_grpc/calculadora.proto` funciona como contrato. Se adicionar um campo novo (tipo `unidade`) bem numerado, clientes antigos costumam ignorar e não quebrar, o que parece ser uma vantagem prática. Em REST, sem um schema forte, a evolução depende mais de documentação e boas práticas.

4) Escolha de tecnologia

Minha sugestão seria usar gRPC entre serviços internos (já que a tipagem e o desempenho ajudam) e REST para APIs públicas (já que JSON é mais acessível no geral). No lab, o `t4_grpc/cliente_grpc.py` mostrou chamadas tipadas, e o `t3_rest/cliente_rest.py` mostrou a facilidade dos testes com HTTP/JSON.

5) Conexão com Labs anteriores

Fazer a chamada remota "parecer" local é confortável, mas esconde problemas reais como falha de redes, latência, timeouts, e com isso é necessário pensar em soluções como retries. Notei isso ao testar `t1_xmlrpc/cliente_xmlrpc.py` e o stub manual. Uma falha de rede não é a mesma coisa que uma exceção local, então acaba exigindo um tratamento específico diferente, o que pode ser um problema, dependendo.