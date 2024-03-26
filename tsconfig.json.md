- `typescript@5.x`

|属性名称|类型|默认值|描述|
|--|--|--|--|
|incremental|boolean|true|优化加速|

```json
{
  "compilerOptions": {
    "incremental": true,
    "composite": true,
    "target": "esnext",
    "module": "esnext",
    "useDefineForClassFields": true,
    "declaration": true,
    "removeComments": true,
    "sourceMap": true,
    "esModuleInterop": true,
    "lib": ["ESNext", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,
    "types": ["vite/client", "node", "vitest/globals"],

    /* 路径别名 */
    "baseUrl": "./",
    "paths": {
      "@/*": ["./examples/*"],
      "~/*": ["./packages/*"],
      "^/*": ["./mobile/*"],
      "#/*": ["./dist/packages/*"]
    },

    /* 模块解析策略 */
    "moduleResolution": "Bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "preserve",

    /* 校验 */
    "strict": true
  },
  "include": ["examples/**/*.ts", "examples/**/*.vue", "mobile/**/*.ts", "mobile/**/*.vue", "tests/**/*.ts", "packages/**/*.ts", "packages/**/*.vue", "typings/shims-vue.d.ts"],
  "exclude": ["node_modules"]
}

```