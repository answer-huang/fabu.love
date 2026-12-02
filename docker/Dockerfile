FROM node:24

RUN apt-get update && apt-get install -y build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev

# 设置目录
RUN mkdir -p /opt/data /opt/server /opt/web /opt/logs /opt/docker

# copy docker entrypoint file
WORKDIR /opt/docker
ADD docker/docker-entrypoint.sh /opt/docker

# 增加前端页面显示
WORKDIR /opt/client
ADD client /opt/client
RUN npm install --no-audit --no-fund --registry=https://registry.npmmirror.com
RUN npm run build
RUN #npm run build:development

# 增加server
WORKDIR /opt/server
ADD server /opt/server
RUN npm install --no-audit --no-fund --registry=https://registry.npmmirror.com

EXPOSE 9898

ENTRYPOINT ["/opt/docker/docker-entrypoint.sh"]
