# 进入目录
cd ARTEX-0.7.0

# 0. 前端依赖
cd web && npm ci && cd ..

# 1. 前端静态导出 → web/out/
cd web && npm run build:static && cd ..

# 2. 拷进内嵌目录
rm -rf server/webui/dist && cp -r web/out server/webui/dist

# 3. 编译
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -tags embedui -ldflags "-s -w -X main.version=0.7.1" -o artex ./cmd/artex

# 4. 自验证
./artex -h

用官方的 start.sh 拉起
ARTEX_SANDBOX=off ARTEX_ALLOW_UNISOLATED=1 nohup /root/Desktop/artex-0.7.1-linux-amd64/start.sh -addr 0.0.0.0:8787 -exec-uid -1 -exec-gid -1 > /root/Desktop/artex-0.7.1-linux-amd64/artex.log 2>&1 &
