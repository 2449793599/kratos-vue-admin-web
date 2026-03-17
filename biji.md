# 笔记

## 1. 启动项目

```
npm install
npm run dev
```

## 2. 服务配置

```
server: {
    host: '0.0.0.0',
    port: VITE_PORT,
    open: VITE_OPEN,
    proxy: {
        '/api': {
            target: 'http://127.0.0.1:8001',
            // 测试环境
            // target: 'http://kva-api.bullteam.cn',
            ws: true,
            changeOrigin: true,
            rewrite: (path) => path.replace(/^\/api/, '/'),
        },
    },
},
```

默认连接官方后台服务

## 3. 关闭提交前置钩子
```
.husky/pre-commit
```
