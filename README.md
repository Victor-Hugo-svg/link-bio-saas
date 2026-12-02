# SaaS de Páginas de Link na Bio Personalizadas para Criadores

## Integrantes da Equipe
- João Paulo Costa Sales
- Victor Hugo Cândido Feitoza
- Vinicius Coelho de Matos Batista
- Matheus Lopes Cundari

## Descrição do Projeto
Plataforma SaaS baseada em microsserviços (Tema 9) para exibição de páginas de link na bio e rastreamento de cliques em tempo real, utilizando o perfil `criador1` pré-carregado e armazenamento em memória como cenário de demonstração da arquitetura distribuída.

## Motivos da Seleção do Projeto
Escolhemos este projeto por se encaixar em uma arquitetura de microsserviços com demanda variável de tráfego. Quando um criador publica um link viral, o microsserviço de exibição de páginas (`pages-service`) recebe picos de acesso e escala automaticamente via Kubernetes (HPA, de 2 a 5 réplicas ao atingir 50% de CPU), enquanto o serviço de rastreamento (`analytics-service`) contabiliza os cliques de forma isolada, com toda a operação monitorada em tempo real via Prometheus e Grafana.

## Diagrama de Arquitetura (UML - Componentes)
```mermaid
flowchart TD
    User((Usuário / Criador)) --> Nginx[API Gateway - Nginx]
    Nginx --> Pages[Microsserviço: Pages Service]
    Nginx --> Analytics[Microsserviço: Analytics Service]
    Prometheus[Prometheus] -->|Coleta /metrics| Pages
    Prometheus -->|Coleta /metrics| Analytics
    Grafana[Grafana Dashboards] -->|Consulta| Prometheus
```

## Como Executar

### 1. Via Docker Compose
Suba toda a infraestrutura (API Gateway, Microsserviços, Prometheus e Grafana):
```bash
docker compose up --build -d
```
- **API Gateway (Nginx):** `http://localhost:8080/pages/criador1`
- **Documentação Swagger (Pages):** `http://localhost:8000/docs`
- **Documentação Swagger (Analytics):** `http://localhost:8001/docs`
- **Prometheus:** `http://localhost:9090`
- **Grafana:** `http://localhost:3000` (usuário: `admin` / senha: `admin`)

### 2. Via Kubernetes (Minikube)
Como os manifests utilizam `imagePullPolicy: Never`, carregue as imagens locais para o cluster e ative o coletor de métricas antes de aplicar os arquivos:
```bash
# Carregar imagens locais no Minikube
minikube image load linkbio-pages:1.0
minikube image load linkbio-analytics:1.0

# Ativar o Metrics Server para o HPA funcionar
minikube addons enable metrics-server

# Aplicar Deployments, Services e HPA
kubectl apply -f k8s/
kubectl get pods
kubectl get hpa
minikube service pages-service --url
minikube service analytics-service --url
```

### Endpoints Disponíveis (substitua `<URL>` pelo endereço gerado com `minikube service <nome-do-servico> --url`)

**Pages Service** (use o endereço gerado por `minikube service pages-service --url`):
- `GET <URL_PAGES>/pages/criador1` — Retorna os dados e links do perfil
- `GET <URL_PAGES>/docs` — Documentação interativa (Swagger UI)
- `GET <URL_PAGES>/metrics` — Métricas expostas para o Prometheus

**Analytics Service** (use o endereço gerado por `minikube service analytics-service --url`):
- `GET <URL_ANALYTICS>/docs` — Interface Swagger para testar o registro de cliques (`POST /track/{link_id}`)
- `GET <URL_ANALYTICS>/metrics` — Métricas expostas para o Prometheus

### Teste de Escalonamento Automático (HPA)

Para validar o `HorizontalPodAutoscaler` criando novas réplicas sob alta demanda de CPU, abra dois terminais separados:

1. **Monitorar o HPA em tempo real (Terminal 1):**
   ```bash
   kubectl get hpa -w
   ```

2. **Simular pico de acesso (Terminal 2):**
   ```bash
   kubectl run gerador-carga --rm -i --tty --image=busybox:1.28 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://pages-service:8000/pages/criador1; done"
   ```
   *(Acompanhe no Terminal 1 o uso de CPU ultrapassar `50%` e o número de réplicas escalar automaticamente de `2` até `5`. Pressione `Ctrl + C` para encerrar o teste).*
