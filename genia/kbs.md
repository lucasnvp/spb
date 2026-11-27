# Aplicar nueva setting RAG_EMBEDDING_CONCURRENT_REQUESTS

cd desafia-repo/
make provision SLUG=municipio

# Traer cambios de openwebui models

clients/municipio/
git pull origin main

# Copiar jsons de openwebui

cd desafia-repo/
cp clients/escobar/openwebui-sync/init_data/users.json clients/municipio/openwebui-sync/init_data
cp clients/escobar/openwebui-sync/init_data/groups.json clients/municipio/openwebui-sync/init_data
cp clients/escobar/openwebui-sync/init_data/knowledge_bases.json clients/municipio/openwebui-sync/init_data
cp clients/escobar/openwebui-sync/init_data/models.json clients/municipio/openwebui-sync/init_data

# Modificar los jsons con datos del municipio

cd desafia-repo/clients/municipio/openwebui-sync/init_data
nano users.json
nano groups.json
nano knowledge_bases.json
nano models.json

# Agregar password

cd desafia-repo/clients/escobar/openwebui-sync/init_data/.env.openwebui.secrets

```
LUCASF_PASSWORD=l3QDB2Zi
```

# Modificar name del oikb

cd desafia-repo/clients/municipio/openwebui-sync/init_data

nano .oikb.yaml

```
sources:
  - name: local-rag-src -> name: municipio-rag-src
```

# Aregar en config/.env.openwebui

cd desafia-repo/clients/municipio

OPENWEBUI_KNOWLEDGE_BASES_JSON_PATH=openwebui-sync/init_data/knowledge_bases.json
OPENWEBUI_MODELS_JSON_PATH=openwebui-sync/init_data/models.json

# Exportar URL para los scripts

export WEBUI_URL="http://$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' municipio-open-webui-1):8080"

# Correr scripts

cd desafia-repo/clients/municipio/openwebui-sync/scripts
WEBUI_DRY_RUN=1 ./init_users.sh
WEBUI_DRY_RUN=0 ./init_users.sh
WEBUI_DRY_RUN=1 ./init_groups.sh
WEBUI_DRY_RUN=0 ./init_groups.sh
WEBUI_DRY_RUN=1 ./init_kb.sh
WEBUI_DRY_RUN=0 ./init_kb.sh
WEBUI_DRY_RUN=1 ./init_model.sh
WEBUI_DRY_RUN=0 ./init_model.sh

# Re crear oikb para que tome la nueva KB

cd desafia-repo/
make kb-apply SLUG=municipio

# Luego

1. Copiar los documentos al bind de OIKB:

```
rsync -avz --progress -e "ssh -p 2022" \
./documentos/ desafia@chat.labestia.camba.coop:/home/ubuntu/desafia/clients/municipio/openwebui-sync/init_data/local-rag-src/
```

2. Esperar el intervalo (OIKB_INTERVAL=5m) para que detecte los archivos
3. Verificar:
   docker ps --filter name=municipio-oikb-1
   docker logs --tail 80 municipio-oikb-1
   En Open WebUI → Knowledge, la KB debería ir mostrando los archivos que ingiere OIKB. Sin documentos en local-rag-src/, la KB queda creada pero vacía.

