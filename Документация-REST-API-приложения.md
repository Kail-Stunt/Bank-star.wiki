Ниже представлено полное описание всех доступных эндпоинтов рекомендательного сервиса банка «Стар» в формате Swagger/OpenAPI.
```javascript
     "openapi": "3.1.0"
     "info": 
       "title": "Bank Start API"
       "description": "API для управления рекомендациями продуктов банка. Поддерживает динамические правила рекомендаций статистику срабатываний и  интеграцию с Telegram-ботом."
       "contact": 
           "name": "Bank Start Team"
           "email": "support@bank-start.example.com"
      
       "license": 
           "name": "Apache 2.0"
           "url": "https://www.apache.org/licenses/LICENSE-2.0"
      
       "version": "0.0.1"
  
     "servers": [      
           "url": "http://localhost:8080"
           "description": "Generated server url"      
     ]
     "tags": [
          "name": "Rule Management"
          "description": "API для управления динамическими правилами рекомендаций"
          "name": "Management"
          "description": "Административные эндпоинты для управления сервисом"
          "name": "Recommendations"
          "description": "API для получения рекомендаций пользователей"
     ]
     "paths": 
       "/rule": 
           "get": 
               "tags": [
                 "Rule Management"
               ]
               "summary": "Получение всех правил"
               "description": "Возвращает список всех динамических правил рекомендаций"
               "operationId": "getAllRules"
               "responses": 
                 "200": 
                     "description": "Список правил получен"
                     "content": 
                         "*/*": 
                           "schema": 
                               "$ref": "#/components/schemas/RuleListResponse"
           "post": 
               "tags": [
                 "Rule Management"
               ]
               "summary": "Создание нового правила рекомендаций"
               "description": "Создаёт новое динамическое правило с условиями и рекомендуемым продуктом"
               "operationId": "createRule"
               "requestBody": 
                 "content": 
                     "application/json": 
                         "schema": 
                           "$ref": "#/components/schemas/DynamicRuleRequest"
                 "required": true
            
               "responses": 
                 "200": 
                     "description": "Правило успешно создано"
                     "content": 
                         "*/*": 
                           "schema": 
                               "$ref": "#/components/schemas/DynamicRuleResponse"
                 "400": 
                     "description": "Некорректный формат запроса"
                     "content": 
                         "*/*": 
                           "schema": 
                               "$ref": "#/components/schemas/DynamicRuleResponse"
       "/management/clear-caches": 
           "post": 
               "tags": [
                 "Management"
               ]
               "summary": "Очистка всех кешей"
               "description": "Инвалидирует все кеші Caffeine (productTypeCache transactionSumCache transactionCountCache)"
               "operationId": "clearCaches"
               "responses": 
                 "200": 
                     "description": "Кеши успешно очищены"
                     "content": 
                         "*/*": 
                           "schema": 
                               "type": "object"
                               "additionalProperties": 
                                   "type": "string"
       "/rule/stats": 
           "get": 
               "tags": [
                 "rule-stats-controller"
                 "Rule Management"
               ]
               "summary": "Статистика срабатываний правил"
               "description": "Возвращает количество срабатываний для каждого динамического правила"
               "operationId": "getRuleStats"
               "responses": 
                 "200": 
                     "description": "Статистика получена"
                     "content": 
                         "*/*": 
                           "schema": 
                               "$ref": "#/components/schemas/RuleStatsResponse"
       "/recommendation/user_id": 
           "get": 
               "tags": [
                 "Recommendations"
               ]
               "summary": "Получение рекомендаций"
               "description": "Возвращает список рекомендаций для пользователя на основе его транзакций и правил"
               "operationId": "getRecommendations"
               "parameters": [
                     "name": "user_id"
                     "in": "path"
                     "description": "UUID пользователя"
                     "required": true
                     "schema": 
                         "type": "string"
                         "format": "uuid"
               ]
               "responses": 
                 "200": 
                     "description": "Рекомендации получены"
                     "content": 
                         "*/*": 
                           "schema": 
                               "$ref": "#/components/schemas/RecommendationDTO"
                 "400": 
                     "description": "Некорректный формат user_id"
                     "content": 
                         "*/*": 
                           "schema": 
                               "$ref": "#/components/schemas/RecommendationDTO"
       "/management/info": 
           "get": 
               "tags": [
                 "Management"
               ]
               "summary": "Информация о сервисе"
               "description": "Возвращает название и версию сервиса для мониторинга"
               "operationId": "getInfo"
               "responses": 
                 "200": 
                     "description": "Информация о сервисе"
                     "content": 
                         "*/*": 
                           "schema": 
                               "type": "object"
                               "additionalProperties": 
                                   "type": "string"
       "/rule/product_id": 
           "delete": 
               "tags": [
                 "Rule Management"
               ]
               "summary": "Удаление правила"
               "description": "Удаляет динамическое правило по идентификатору продукта вместе со статистикой"
               "operationId": "deleteRule"
               "parameters": [                
                    "name": "product_id"
                    "in": "path"
                    "required": true
                    "schema": 
                      "type": "string"
                    ]
               "responses": 
                 "204": 
                     "description": "Правило успешно удалено"
                
                 "404": 
                     "description": "Правило не найдено"
     "components": 
       "schemas": 
           "DynamicRuleRequest": 
               "type": "object"
               "properties": 
                 "product_name": 
                     "type": "string"                
                 "product_id": 
                     "type": "string"                
                 "product_text": 
                     "type": "string"                
                 "rule": 
                     "type": "array"
                     "items": 
                         "$ref": "#/components/schemas/RuleQueryRequest"
           "RuleQueryRequest": 
               "type": "object"
               "properties": 
                 "query": 
                     "type": "string"                
                 "arguments": 
                     "type": "array"
                     "items": 
                         "type": "string"                
                 "negate": 
                     "type": "boolean"
           "DynamicRuleResponse": 
               "type": "object"
               "properties": 
                 "id": 
                     "type": "string"
                     "format": "uuid"                
                 "product_name": 
                     "type": "string"                
                 "product_id": 
                     "type": "string"                 
                 "product_text": 
                     "type": "string"                
                 "rule": 
                     "type": "array"
                     "items": 
                         "$ref": "#/components/schemas/RuleQueryResponse"
           "RuleQueryResponse": 
               "type": "object"
               "properties": 
                 "query": 
                     "type": "string"                
                 "arguments": 
                     "type": "array"
                     "items": 
                         "type": "string"                
                 "negate": 
                     "type": "boolean"
           "RuleListResponse": 
               "type": "object"
               "properties": 
                 "data": 
                     "type": "array"
                     "items": 
                         "$ref": "#/components/schemas/DynamicRuleResponse"
           "RuleStatItem": 
               "type": "object"
               "properties": 
                 "rule_id": 
                     "type": "string"
                     "format": "uuid"                
                 "count": 
                     "type": "integer"
                     "format": "int64"          
           "RuleStatsResponse": 
               "type": "object"
               "properties": 
                 "stats": 
                     "type": "array"
                     "items": 
                         "$ref": "#/components/schemas/RuleStatItem"
           "RecommendationDTO": 
               "type": "object"
               "properties": 
                 "userId": 
                     "type": "string"                
                 "recommendations": 
                     "type": "array"
                     "items": 
                         "$ref": "#/components/schemas/RecommendationItem"
           "RecommendationItem": 
               "type": "object"
               "properties": 
                 "name": 
                     "type": "string"                
                 "id": 
                     "type": "string"                
                 "text": 
                     "type": "string"
```