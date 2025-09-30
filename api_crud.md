# API CRUD - Exemplos Completos

Este arquivo contém exemplos completos para criar, atualizar e deletar PIs via API.

## 📡 Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/pis` | Listar todos os PIs |
| POST | `/api/pis` | Criar novo PI |
| GET | `/api/pis/{id}/contrato` | Buscar contrato específico |
| PUT | `/api/pis/{id}` | Atualizar PI existente |
| DELETE | `/api/pis/{id}` | Deletar PI |

## 🆕 Criar PI (POST)

### Exemplo Básico
```bash
curl -X POST "https://crm-dev.youngtech.radio.br:8000:8000/api/pis" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "contrato": {
      "idContrato": "11",
      "dataEmissao": "2025-01-15",
      "dataInicio": "2025-01-15",
      "dataTermino": "2025-12-31",
      "portador": "Carteira",
      "tipoNegociacao": "Nota Fiscal",
      "tipoContrato": "Normal",
      "qtdInsercoesDiarias": 3,
      "diasSemana": [1, 2, 3, 4, 5],
      "numeroPI": "15012025",
      "utilizarValorMensal": true,
      "valorMensal": 750.00,
      "utilizarQtdMaximaInsercoes": false,
      "qtdMaximaInsercoes": 0,
      "usarDiscriminacaoNotaFatura": true,
      "discriminacaoNotaFatura": "Ref. PI 15012025.",
      "observacoes": "Novo contrato de publicidade",
      "descricaoPatrocinio": "Contrato patrocina programa Manhã Total",
      "campanha": "Campanha 2025",
      "material": "Material Y",
      "peca": "Peça Y1",
      "formato": "Material ABC",
      "produto": "Produto XYZ",
      "periodo": "Período 2025",
      "pracaVeiculacao": "São Paulo",
      "utilizarLimiteParcelasComissao": false,
      "limiteParcelasComissao": 5,
      "carteiraComissoes": "Carteira Vendas",
      "caracteristicas": ["Manhã", "populares", "música brasileira"],
      "cliente": {
        "idCliente": "7",
        "nome": "LOJA EXEMPLO",
        "razaoSocial": "LOJA EXEMPLO LTDA",
        "slogan": "A MELHOR LOJA DA CIDADE",
        "rua": "Rua das Flores",
        "numero": "123",
        "bairro": "Centro",
        "complemento": "Loja 1",
        "cidade": "São Paulo",
        "uf": "SP",
        "cep": "01234567",
        "pracaPagto": "São Paulo",
        "tipoPessoa": "J",
        "ie_rg": "123.456.789",
        "cnpj_cpf": "12.345.678/0001-90",
        "inscricaoMunicipal": "123456789",
        "classificacao": "Comercial/Industrial",
        "fone": "(11) 1234-5678",
        "celular": "(11) 98765-4321",
        "contato": "João Silva",
        "cfop": "5.303",
        "ramoAtividade": "Varejo",
        "email": "contato@lojaexemplo.com",
        "observacoes": "Cliente novo",
        "dataFundacao": "2020-01-01",
        "dataCadastro": "2025-01-15",
        "enderecoCobranca": {
          "rua": "Rua das Flores",
          "numero": "123",
          "bairro": "Centro",
          "complemento": "Loja 1",
          "cidade": "São Paulo",
          "uf": "SP",
          "cep": "01234567"
        },
        "contatos": [
          {
            "idContato": "20001",
            "nome": "Maria Santos",
            "dataNascimento": "1985-05-10",
            "fone": "11987654321",
            "email1": "maria@lojaexemplo.com",
            "email2": "maria.santos@lojaexemplo.com"
          }
        ]
      },
      "comissoes": [
        {
          "categoria": "Representante",
          "percentualRateio": 100.00,
          "valorNominal": null,
          "representante": {
            "idRepresentante": "60001",
            "nome": "Carlos Representante",
            "razaoSocial": "",
            "rua": "Rua dos Representantes",
            "numero": "456",
            "complemento": "Sala 2",
            "bairro": "Centro",
            "cep": "01234567",
            "cidade": "São Paulo",
            "uf": "SP",
            "email": "carlos@representante.com",
            "fone": "11 2345-6789",
            "celular": "11 98765-4321",
            "tipoPessoa": "F",
            "cnpj_cpf": "123.456.789-00",
            "ie_rg": "12.345.678-9",
            "dataNascimento": "1980-03-15",
            "agenciaPublicidade": false,
            "percentualComissaoPadrao": 8.00,
            "observacoes": "",
            "responsavelClienteContrato": true
          }
        }
      ],
      "faturas": [
        {
          "idFatura": "13",
          "numeroParcela": 1,
          "dataVencimento": "2025-02-15",
          "portador": "Carteira",
          "valor": 750.00,
          "inicioPrestacaoServico": "2025-01-15",
          "fimPrestacaoServico": "2025-02-14",
          "funcionarioResponsavel": "Sistema",
          "dataApropriacao": "2025-01-15",
          "contraApresentacao": false,
          "observacoes": ""
        }
      ],
      "programas": [
        {
          "programa": {
            "idPrograma": "6",
            "sigla": "MHT",
            "nome": "Manhã Total"
          },
          "percentualParticipacao": 100.00
        }
      ],
      "itens": [
        {
          "idItem": "300001",
          "dataInicial": "2025-01-15",
          "dataFinal": "2025-12-31",
          "horarioInicial": "06:00:00",
          "horarioFinal": "12:00:00",
          "qtdeDiaria": 3,
          "tipoItem": "Spot 30seg",
          "diasSemana": [1, 2, 3, 4, 5],
          "mapaInsercoes": [],
          "comerciais": [
            {
              "idComercialItem": "400001",
              "tempo": 30.000000,
              "ramoAtividade": "Varejo",
              "comercial": {
                "idComercial": "3001",
                "nome": "Spot Loja Exemplo",
                "arquivo": "spot_loja_exemplo.mp3",
                "tempo": 30.000000,
                "tipo": "Áudio",
                "inicioVigencia": "2025-01-15",
                "terminoVigencia": "2025-12-31"
              }
            }
          ]
        }
      ]
    }
  }'
```

### Resposta de Sucesso
```json
{
  "success": true,
  "message": "PI criado com sucesso",
  "contrato": {
    "idContrato": "11",
    "dataEmissao": "2025-01-15",
    "numeroPI": "15012025",
    "valorMensal": 750.00,
    "cliente": {
      "idCliente": "7",
      "nome": "LOJA EXEMPLO",
      "cnpj_cpf": "12.345.678/0001-90"
    }
  }
}
```

## ✏️ Atualizar PI (PUT)

### Exemplo de Atualização
```bash
curl -X PUT "https://crm-dev.youngtech.radio.br:8000:8000/api/pis/2" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "contrato": {
      "idContrato": "11",
      "dataEmissao": "2025-01-15",
      "dataInicio": "2025-01-15",
      "dataTermino": "2025-12-31",
      "portador": "Carteira",
      "tipoNegociacao": "Nota Fiscal",
      "tipoContrato": "Normal",
      "qtdInsercoesDiarias": 5,
      "diasSemana": [1, 2, 3, 4, 5, 6],
      "numeroPI": "15012025",
      "utilizarValorMensal": true,
      "valorMensal": 1000.00,
      "utilizarQtdMaximaInsercoes": false,
      "qtdMaximaInsercoes": 0,
      "usarDiscriminacaoNotaFatura": true,
      "discriminacaoNotaFatura": "Ref. PI 15012025 - ATUALIZADO",
      "observacoes": "Contrato atualizado - aumento de inserções",
      "descricaoPatrocinio": "Contrato patrocina programa Manhã Total - ATUALIZADO",
      "campanha": "Campanha 2025 - ATUALIZADA",
      "material": "Material Y - ATUALIZADO",
      "peca": "Peça Y1 - ATUALIZADA",
      "formato": "Material ABC - ATUALIZADO",
      "produto": "Produto XYZ - ATUALIZADO",
      "periodo": "Período 2025 - ATUALIZADO",
      "pracaVeiculacao": "São Paulo",
      "utilizarLimiteParcelasComissao": false,
      "limiteParcelasComissao": 5,
      "carteiraComissoes": "Carteira Vendas",
      "caracteristicas": ["Manhã", "populares", "música brasileira", "atualizado"],
      "cliente": {
        "idCliente": "7",
        "nome": "LOJA EXEMPLO ATUALIZADA",
        "razaoSocial": "LOJA EXEMPLO LTDA",
        "slogan": "A MELHOR LOJA DA CIDADE - ATUALIZADA",
        "rua": "Rua das Flores",
        "numero": "123",
        "bairro": "Centro",
        "complemento": "Loja 1",
        "cidade": "São Paulo",
        "uf": "SP",
        "cep": "01234567",
        "pracaPagto": "São Paulo",
        "tipoPessoa": "J",
        "ie_rg": "123.456.789",
        "cnpj_cpf": "12.345.678/0001-90",
        "inscricaoMunicipal": "123456789",
        "classificacao": "Comercial/Industrial",
        "fone": "(11) 1234-5678",
        "celular": "(11) 98765-4321",
        "contato": "João Silva",
        "cfop": "5.303",
        "ramoAtividade": "Varejo",
        "email": "contato@lojaexemplo.com",
        "observacoes": "Cliente atualizado",
        "dataFundacao": "2020-01-01",
        "dataCadastro": "2025-01-15",
        "enderecoCobranca": {
          "rua": "Rua das Flores",
          "numero": "123",
          "bairro": "Centro",
          "complemento": "Loja 1",
          "cidade": "São Paulo",
          "uf": "SP",
          "cep": "01234567"
        },
        "contatos": [
          {
            "idContato": "20001",
            "nome": "Maria Santos",
            "dataNascimento": "1985-05-10",
            "fone": "11987654321",
            "email1": "maria@lojaexemplo.com",
            "email2": "maria.santos@lojaexemplo.com"
          }
        ]
      },
      "comissoes": [
        {
          "categoria": "Representante",
          "percentualRateio": 100.00,
          "valorNominal": null,
          "representante": {
            "idRepresentante": "60001",
            "nome": "Carlos Representante",
            "razaoSocial": "",
            "rua": "Rua dos Representantes",
            "numero": "456",
            "complemento": "Sala 2",
            "bairro": "Centro",
            "cep": "01234567",
            "cidade": "São Paulo",
            "uf": "SP",
            "email": "carlos@representante.com",
            "fone": "11 2345-6789",
            "celular": "11 98765-4321",
            "tipoPessoa": "F",
            "cnpj_cpf": "123.456.789-00",
            "ie_rg": "12.345.678-9",
            "dataNascimento": "1980-03-15",
            "agenciaPublicidade": false,
            "percentualComissaoPadrao": 8.00,
            "observacoes": "",
            "responsavelClienteContrato": true
          }
        }
      ],
      "faturas": [
        {
          "idFatura": "13",
          "numeroParcela": 1,
          "dataVencimento": "2025-02-15",
          "portador": "Carteira",
          "valor": 1000.00,
          "inicioPrestacaoServico": "2025-01-15",
          "fimPrestacaoServico": "2025-02-14",
          "funcionarioResponsavel": "Sistema",
          "dataApropriacao": "2025-01-15",
          "contraApresentacao": false,
          "observacoes": "Valor atualizado"
        }
      ],
      "programas": [
        {
          "programa": {
            "idPrograma": "6",
            "sigla": "MHT",
            "nome": "Manhã Total"
          },
          "percentualParticipacao": 100.00
        }
      ],
      "itens": [
        {
          "idItem": "300001",
          "dataInicial": "2025-01-15",
          "dataFinal": "2025-12-31",
          "horarioInicial": "06:00:00",
          "horarioFinal": "12:00:00",
          "qtdeDiaria": 5,
          "tipoItem": "Spot 30seg",
          "diasSemana": [1, 2, 3, 4, 5, 6],
          "mapaInsercoes": [],
          "comerciais": [
            {
              "idComercialItem": "400001",
              "tempo": 30.000000,
              "ramoAtividade": "Varejo",
              "comercial": {
                "idComercial": "3001",
                "nome": "Spot Loja Exemplo - ATUALIZADO",
                "arquivo": "spot_loja_exemplo_atualizado.mp3",
                "tempo": 30.000000,
                "tipo": "Áudio",
                "inicioVigencia": "2025-01-15",
                "terminoVigencia": "2025-12-31"
              }
            }
          ]
        }
      ]
    }
  }'
```

### Resposta de Sucesso
```json
{
  "success": true,
  "message": "PI atualizado com sucesso",
  "contrato": {
    "idContrato": "11",
    "dataEmissao": "2025-01-15",
    "numeroPI": "15012025",
    "valorMensal": 1000.00,
    "cliente": {
      "idCliente": "7",
      "nome": "LOJA EXEMPLO ATUALIZADA"
    }
  }
}
```

## 🗑️ Deletar PI (DELETE)

### Exemplo de Exclusão
```bash
curl -X DELETE "https://crm-dev.youngtech.radio.br:8000:8000/api/pis/2" \
  -H "Accept: application/json"
```

### Resposta de Sucesso
```json
{
  "success": true,
  "message": "PI excluído com sucesso"
}
```

## 💻 Exemplos em PHP

### Criar PI
```php
<?php

function createPI($contratoData) {
    $url = 'https://crm-dev.youngtech.radio.br:8000:8000/api/pis';
    
    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode(['contrato' => $contratoData]));
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        'Content-Type: application/json',
        'Accept: application/json'
    ]);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    
    $response = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    
    return [
        'status' => $httpCode,
        'data' => json_decode($response, true)
    ];
}

// Exemplo de uso
$contratoData = [
    'idContrato' => '12',
    'dataEmissao' => '2025-01-20',
    'numeroPI' => '20012025',
    'valorMensal' => 500.00,
    'cliente' => [
        'idCliente' => '8',
        'nome' => 'EMPRESA TESTE',
        'cnpj_cpf' => '98.765.432/0001-10',
        'email' => 'contato@empresateste.com',
        'fone' => '(11) 9999-8888'
    ]
];

$result = createPI($contratoData);

if ($result['status'] === 201) {
    echo "PI criado com sucesso!\n";
    echo "ID: " . $result['data']['contrato']['idContrato'] . "\n";
} else {
    echo "Erro ao criar PI: " . $result['data']['message'] . "\n";
}
?>
```

### Atualizar PI
```php
<?php

function updatePI($piId, $contratoData) {
    $url = "https://crm-dev.youngtech.radio.br:8000:8000/api/pis/{$piId}";
    
    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'PUT');
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode(['contrato' => $contratoData]));
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        'Content-Type: application/json',
        'Accept: application/json'
    ]);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    
    $response = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    
    return [
        'status' => $httpCode,
        'data' => json_decode($response, true)
    ];
}

// Exemplo de uso
$piId = 2;
$contratoData = [
    'idContrato' => '12',
    'valorMensal' => 750.00,
    'observacoes' => 'Contrato atualizado via API',
    'cliente' => [
        'idCliente' => '8',
        'nome' => 'EMPRESA TESTE ATUALIZADA',
        'cnpj_cpf' => '98.765.432/0001-10',
        'email' => 'contato@empresateste.com',
        'fone' => '(11) 9999-8888'
    ]
];

$result = updatePI($piId, $contratoData);

if ($result['status'] === 200) {
    echo "PI atualizado com sucesso!\n";
} else {
    echo "Erro ao atualizar PI: " . $result['data']['message'] . "\n";
}
?>
```

### Deletar PI
```php
<?php

function deletePI($piId) {
    $url = "https://crm-dev.youngtech.radio.br:8000:8000/api/pis/{$piId}";
    
    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'DELETE');
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        'Accept: application/json'
    ]);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    
    $response = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    
    return [
        'status' => $httpCode,
        'data' => json_decode($response, true)
    ];
}

// Exemplo de uso
$piId = 2;
$result = deletePI($piId);

if ($result['status'] === 200) {
    echo "PI deletado com sucesso!\n";
} else {
    echo "Erro ao deletar PI: " . $result['data']['message'] . "\n";
}
?>
```

## 🧪 Testes Automatizados

### Script de Teste CRUD
```bash
#!/bin/bash

BASE_URL="https://crm-dev.youngtech.radio.br:8000:8000/api/pis"

echo "=== TESTE CRUD API PI ==="

# 1. Criar PI
echo "1. Criando PI..."
CREATE_RESPONSE=$(curl -s -X POST "$BASE_URL" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "contrato": {
      "idContrato": "TEST001",
      "dataEmissao": "2025-01-20",
      "numeroPI": "TEST20012025",
      "valorMensal": 300.00,
      "cliente": {
        "idCliente": "TEST001",
        "nome": "CLIENTE TESTE",
        "cnpj_cpf": "11.111.111/0001-11",
        "email": "teste@teste.com",
        "fone": "(11) 1111-1111"
      }
    }
  }')

echo "Resposta: $CREATE_RESPONSE"

# 2. Buscar PI criado
echo "2. Buscando PI criado..."
PI_ID=$(echo $CREATE_RESPONSE | jq -r '.contrato.idContrato')
GET_RESPONSE=$(curl -s "$BASE_URL/$PI_ID/contrato")
echo "Resposta: $GET_RESPONSE"

# 3. Atualizar PI
echo "3. Atualizando PI..."
UPDATE_RESPONSE=$(curl -s -X PUT "$BASE_URL/$PI_ID" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "contrato": {
      "idContrato": "TEST001",
      "dataEmissao": "2025-01-20",
      "numeroPI": "TEST20012025",
      "valorMensal": 500.00,
      "observacoes": "PI atualizado via teste",
      "cliente": {
        "idCliente": "TEST001",
        "nome": "CLIENTE TESTE ATUALIZADO",
        "cnpj_cpf": "11.111.111/0001-11",
        "email": "teste@teste.com",
        "fone": "(11) 1111-1111"
      }
    }
  }')

echo "Resposta: $UPDATE_RESPONSE"

# 4. Deletar PI
echo "4. Deletando PI..."
DELETE_RESPONSE=$(curl -s -X DELETE "$BASE_URL/$PI_ID" \
  -H "Accept: application/json")

echo "Resposta: $DELETE_RESPONSE"

echo "=== TESTE CONCLUÍDO ==="
```

## 📊 Códigos de Status HTTP

| Código | Descrição |
|--------|-----------|
| 200 | Sucesso (GET, PUT) |
| 201 | Criado com sucesso (POST) |
| 422 | Dados inválidos |
| 404 | PI não encontrado |
| 500 | Erro interno do servidor |

## ⚠️ Validações

### Campos Obrigatórios
- `contrato.cliente.nome`
- `contrato.cliente.cnpj_cpf`

### Campos Opcionais
- Todos os outros campos são opcionais
- Valores padrão serão aplicados se não fornecidos

## 🔧 Troubleshooting

### Erro 422 - Dados Inválidos
```json
{
  "success": false,
  "message": "Dados inválidos",
  "errors": {
    "contrato.cliente.nome": ["O campo nome é obrigatório."],
    "contrato.cliente.cnpj_cpf": ["O campo cnpj_cpf é obrigatório."]
  }
}
```

### Erro 404 - PI Não Encontrado
```json
{
  "success": false,
  "message": "PI não encontrado"
}
```

### Erro 500 - Erro Interno
```json
{
  "success": false,
  "message": "Erro ao criar PI: [detalhes do erro]"
}
```

## 📚 Documentação Relacionada

- [README.md](README.md) - Guia completo da API
- [CURL_EXAMPLES.md](CURL_EXAMPLES.md) - Exemplos detalhados de cURL
- [COMPLETE_EXAMPLE.md](COMPLETE_EXAMPLE.md) - Exemplo com dados reais
- [API_DOCUMENTATION.md](API_DOCUMENTATION.md) - Documentação técnica

Agora você tem uma API completa com operações CRUD para gerenciar PIs!

