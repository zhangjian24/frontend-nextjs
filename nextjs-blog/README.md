# Next.js 博客

一个用 Next.js 构建的简单博客（Pages Router 模式）。

## 安装 Node.js

推荐使用 **nvm**（Node Version Manager）来管理 Node.js 版本，它可以避免权限问题并支持多版本切换。

### 方法一：使用 nvm（推荐）

1. **安装 nvm**
   ```bash
   # Windows: 下载 nvm-setup.zip
   # 访问 https://github.com/coreybutler/nvm-windows/releases
   # 下载后运行 nvm-setup.exe 按向导安装
   ```

2. **安装 Node.js**
   ```bash
   # 查看可用版本
   nvm list available
   
   # 安装 LTS 版本（推荐）
   nvm install --lts
   
   # 或安装指定版本
   nvm install 18.17.0
   ```

3. **切换版本**
   ```bash
   # 使用最新安装的版本
   nvm use 18.17.0
   
   # 或使用 LTS 版本
   nvm use --lts
   ```

4. **验证安装**
   ```bash
   node -v    # 显示 Node.js 版本
   npm -v     # 显示 npm 版本
   ```

### 方法二：使用安装包

1. **下载安装包**
   - 访问 [Node.js 官网](https://nodejs.org/)
   - 下载 LTS（长期支持）版本

2. **运行安装程序**
   - Windows: 双击 `.msi` 文件
   - 按安装向导完成安装

3. **验证安装**
   ```bash
   node -v
   npm -v
   ``` 

## 安装 pnpm

```bash
npm install --global corepack@latest
corepack enable pnpm
```

## 创建项目
```bash
pnpm create next-app@latest nextjs-blog --use-pnpm --example "https://github.com/vercel/next-learn/tree/main/basics/learn-starter"
```

## 运行项目
```bash
pnpm run dev
```

## 部署项目
```bash
pnpm run build
pnpm run start
```

## 安装 Tailwind CSS
```bash
pnpm.exe add  tailwindcss autoprefixer postcss @tailwindcss/postcss
```

## 安装 sass
```bash
pnpm.exe add  sass
```

## 安装 gray-matter
```bash
pnpm.exe add gray-matter
```

## 安装 remark remark-html
```bash
pnpm.exe add remark remark-html
```

## 安装 date-fns
```bash
pnpm.exe add date-fns
```
