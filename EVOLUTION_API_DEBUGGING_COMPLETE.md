# 🔍 Evolution API - Diagnóstico Completo e Plano de Correção

**Data:** 31 de Outubro de 2025  
**Status:** 🔄 EM ANDAMENTO

---

## 🎯 RESUMO DOS PROBLEMAS

### ✅ O QUE FUNCIONA
1. **Conversas carregam** - 659 conversas obtidas com sucesso
2. **Contatos carregam** - 2032 contatos obtidos com sucesso
3. **Configuração salva** - Credenciais salvas no banco de dados
4. **Teste de conexão** - Evolution API responde corretamente
5. **fetchChats** - Usando POST corretamente (correção anterior aplicada)

### ❌ PROBLEMAS IDENTIFICADOS

#### Problema 1: Mensagens Retornam Vazias
**Log:**
```
✅ Mensagens obtidas com sucesso: 0
POST /api/evolution/messages 200 in 423ms :: {"success":true,"messages":[]}
```

**Causa Provável:**
O endpoint `/chat/findMessages/{instance}` está retornando array vazio. Possíveis causas:
1. Formato do `remoteJid` pode estar incorreto
2. A Evolution API pode precisar de parâmetros adicionais
3. As mensagens podem precisar ser buscadas de forma diferente

**Investigação Necessária:**
- Verificar formato exato do chatId enviado
- Testar diretamente com curl
- Verificar documentação Evolution API v2

#### Problema 2: Sistema de Mídia Não Implementado
Os componentes existem mas faltam:
- AudioPlayer component
- ImageViewer component
- Proxy de mídia para baixar arquivos
- Suporte completo a base64

---

## 🛠️ PLANO DE CORREÇÃO

### Fase 1: Corrigir Busca de Mensagens ⚡ URGENTE

#### Tarefa 1.1: Investigar formato correto do chatId
```bash
# Testar diretamente com a API
curl -X POST \
  "http://103.199.187.145:8080/chat/findMessages/nexus%20intelligence" \
  -H "apikey: 10414D921BD3-4EC3-A745-AC2EBB189044" \
  -H "Content-Type: application/json" \
  -d '{
    "where": {
      "key": {
        "remoteJid": "553186339048@s.whatsapp.net"
      }
    },
    "limit": 100
  }'
```

#### Tarefa 1.2: Verificar alternativas de busca
Testar endpoints alternativos:
- `/chat/findMessages/{instance}` com POST
- `/message/findMessages/{instance}` 
- Parâmetros diferentes no body

#### Tarefa 1.3: Adicionar logs detalhados
No backend (`server/lib/evolutionApi.ts`):
```typescript
export async function fetchMessages(config: EvolutionConfig, chatId: string): Promise<any[]> {
  try {
    const baseUrl = normalizeUrl(config.apiUrl);
    const encodedInstance = encodeURIComponent(config.instance);
    const url = `${baseUrl}/chat/findMessages/${encodedInstance}`;
    
    const payload = {
      where: {
        key: {
          remoteJid: chatId
        }
      },
      limit: 100
    };
    
    console.log('🔍 Fetching messages:');
    console.log('  URL:', url);
    console.log('  ChatId:', chatId);
    console.log('  Payload:', JSON.stringify(payload, null, 2));
    
    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'apikey': config.apiKey,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(payload),
    });

    const responseText = await response.text();
    console.log('  Response Status:', response.status);
    console.log('  Response Body:', responseText.substring(0, 500));

    if (!response.ok) {
      throw new Error(`Evolution API error: ${response.statusText}`);
    }

    const data = JSON.parse(responseText);
    console.log('✅ Mensagens obtidas:', data.length || 0);
    console.log('  Primeira mensagem:', data[0] ? JSON.stringify(data[0], null, 2).substring(0, 200) : 'Nenhuma');
    
    return Array.isArray(data) ? data : [];
  } catch (error) {
    console.error('❌ Erro ao buscar mensagens:', error);
    throw error;
  }
}
```

### Fase 2: Implementar Sistema Completo de Mídia

#### Tarefa 2.1: Criar componentes ausentes

**AudioPlayer.tsx:**
- Player de áudio com controles
- Sistema de prioridade (base64 → dataURL → proxy → URL)
- Indicador de progresso
- Botão de download

**ImageViewer.tsx:**
- Visualizador de imagem
- Sistema de prioridade (base64 → dataURL → proxy → URL)
- Legenda
- Zoom/preview

#### Tarefa 2.2: Implementar proxy de mídia
```typescript
// server/routes/evolution.ts
router.post('/proxy-media', async (req, res) => {
  try {
    const { messageKey } = req.body;
    
    // Buscar mídia via Evolution API
    const response = await fetch(
      `${config.apiUrl}/chat/getBase64FromMediaMessage/${config.instance}`,
      {
        method: 'POST',
        headers: {
          'apikey': config.apiKey,
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          message: {
            key: messageKey
          },
          convertToMp4: false
        }),
      }
    );

    const data = await response.json();
    
    res.json({
      success: true,
      base64: data.base64,
      mimetype: data.mimetype
    });
  } catch (error) {
    console.error('Erro ao baixar mídia:', error);
    res.status(500).json({
      success: false,
      error: error.message
    });
  }
});
```

#### Tarefa 2.3: Atualizar MessageBubble para suportar mídia
- Detectar mediaType
- Renderizar AudioPlayer para áudio
- Renderizar ImageViewer para imagens
- Renderizar player de vídeo
- Download para documentos

#### Tarefa 2.4: Adicionar suporte a base64 nas mensagens
No `convertEvolutionMessage`:
```typescript
// Verificar se Evolution API já retorna base64
if (msg.message?.base64) {
  mediaBase64 = msg.message.base64;
} else if (msg.message?.audioMessage?.base64) {
  mediaBase64 = msg.message.audioMessage.base64;
}
```

### Fase 3: Melhorias de UX

#### Tarefa 3.1: Scroll automático
- ScrollArea deve scrollar até o fim quando mensagens carregam
- Smooth scroll

#### Tarefa 3.2: Loading states
- Skeleton para lista de conversas
- Skeleton para mensagens
- Indicadores de carregamento

#### Tarefa 3.3: Empty states
- Mensagem quando não há conversas
- Mensagem quando não há mensagens no chat
- Instruções para o usuário

### Fase 4: Testes e Validação

#### Checklist de Testes:
- [ ] Conversas carregam corretamente
- [ ] Clicar em conversa carrega mensagens
- [ ] Mensagens de texto aparecem
- [ ] Áudio é reproduzível
- [ ] Imagens são exibidas
- [ ] Vídeos são reproduzíveis
- [ ] Documentos têm botão de download
- [ ] Envio de texto funciona
- [ ] Envio de áudio funciona
- [ ] Envio de imagem funciona
- [ ] Envio de vídeo funciona
- [ ] Scroll automático funciona

---

## 📊 ESTRUTURA DE DADOS

### Mensagem da Evolution API (Exemplo Real)
```json
{
  "key": {
    "id": "3EB0C21234567890ABCDEF",
    "remoteJid": "553186339048@s.whatsapp.net",
    "fromMe": false
  },
  "message": {
    "conversation": "Texto da mensagem"
  },
  "messageTimestamp": 1698765432,
  "pushName": "Nome do Contato"
}
```

### Mensagem com Áudio
```json
{
  "key": {...},
  "message": {
    "audioMessage": {
      "url": "https://mmg.whatsapp.net/...",
      "mimetype": "audio/ogg; codecs=opus",
      "seconds": 5,
      "ptt": true
    },
    "base64": "T2dnUw..."  // Base64 do áudio (se disponível)
  },
  "messageTimestamp": 1698765432
}
```

### Mensagem com Imagem
```json
{
  "key": {...},
  "message": {
    "imageMessage": {
      "url": "https://mmg.whatsapp.net/...",
      "caption": "Legenda da imagem",
      "mimetype": "image/jpeg"
    },
    "base64": "/9j/4AAQSkZJRg..."  // Base64 da imagem (se disponível)
  },
  "messageTimestamp": 1698765432
}
```

---

## 🔧 COMANDOS ÚTEIS

### Testar API diretamente
```bash
# Buscar conversas
curl -X POST \
  "http://103.199.187.145:8080/chat/findChats/nexus%20intelligence" \
  -H "apikey: 10414D921BD3-4EC3-A745-AC2EBB189044"

# Buscar mensagens
curl -X POST \
  "http://103.199.187.145:8080/chat/findMessages/nexus%20intelligence" \
  -H "apikey: 10414D921BD3-4EC3-A745-AC2EBB189044" \
  -H "Content-Type: application/json" \
  -d '{
    "where": {
      "key": {
        "remoteJid": "553186339048@s.whatsapp.net"
      }
    },
    "limit": 50
  }'

# Verificar conexão
curl -X GET \
  "http://103.199.187.145:8080/instance/connectionState/nexus%20intelligence" \
  -H "apikey: 10414D921BD3-4EC3-A745-AC2EBB189044"
```

### Verificar logs no Replit
```bash
# Logs do servidor
tail -f /tmp/logs/Dev_Server_*.log | grep -i message

# Filtrar apenas Evolution API
tail -f /tmp/logs/Dev_Server_*.log | grep -i evolution
```

---

## 📝 PRÓXIMOS PASSOS (Prioridade)

1. **🔥 URGENTE:** Corrigir busca de mensagens
   - Adicionar logs detalhados
   - Testar com curl
   - Verificar documentação Evolution API v2

2. **⚡ ALTA:** Implementar componentes de mídia
   - AudioPlayer
   - ImageViewer
   - Proxy de mídia

3. **📱 MÉDIA:** Melhorias de UX
   - Scroll automático
   - Loading states
   - Empty states

4. **📚 BAIXA:** Documentação
   - Guia de troubleshooting
   - Exemplos de uso
   - FAQs

---

## ✅ CRITÉRIOS DE SUCESSO

O sistema estará funcionando perfeitamente quando:
1. ✅ Conversas carregam e aparecem na lista
2. ✅ Clicar em conversa carrega e exibe mensagens
3. ✅ Mensagens de texto são exibidas corretamente
4. ✅ Áudio pode ser reproduzido
5. ✅ Imagens são visualizadas
6. ✅ Vídeos podem ser assistidos
7. ✅ Documentos podem ser baixados
8. ✅ É possível enviar todos os tipos de mensagens
9. ✅ Scroll funciona corretamente
10. ✅ Loading e empty states estão implementados

---

**Arquivo:** `EVOLUTION_API_DEBUGGING_COMPLETE.md`  
**Última Atualização:** 31 de Outubro de 2025  
**Status:** 🔄 EM ANDAMENTO
