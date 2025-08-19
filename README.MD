npm i typescript ts-node ts-lib @types/node

# Để kiểm tra version tsc: npx tsc -v

# Để chuyển đổi file .ts --> .js : npx tsc index.ts (Nó sẽ tạo ra file cùng tên với đuôi .js)

## Để chạy file .js sau khi chuyển đổi: node index.js

# Để chạy thẳng file .ts: npx ts-node index.ts

npm i -D jest typescript
npm i -D ts-jest @types/jest
npx ts-jest config:init

npm install --save-dev jest typescript ts-jest @types/jest