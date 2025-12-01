This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

### 방법 1: Vercel CLI 사용 (권장)

1. **Vercel CLI 설치**
   ```bash
   pnpm add -g vercel
   ```

2. **Vercel에 로그인**
   ```bash
   vercel login
   ```
   브라우저가 열리면 로그인하세요.

3. **프로젝트 배포**
   ```bash
   vercel
   ```
   처음 배포 시 몇 가지 질문이 나옵니다:
   - "Set up and deploy?" → **Y** 입력
   - "Which scope?" → 본인의 계정 선택
   - "Link to existing project?" → **N** 입력 (처음 배포)
   - "What's your project's name?" → 원하는 이름 입력 또는 Enter
   - "In which directory is your code located?" → **./** 입력

4. **환경 변수 설정**
   배포 후 Vercel 대시보드에서 환경 변수를 설정해야 합니다:
   - https://vercel.com 접속
   - 프로젝트 선택 → Settings → Environment Variables
   - 다음 두 개 추가:
     - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` = (Clerk 대시보드에서 복사)
     - `CLERK_SECRET_KEY` = (Clerk 대시보드에서 복사)
   - 환경 변수 추가 후 "Redeploy" 클릭

### 방법 2: GitHub 연동

1. GitHub에 코드 업로드
2. https://vercel.com 접속
3. "Add New..." → "Project" 클릭
4. GitHub 저장소 선택 후 배포

### 배포 후 확인사항

- ✅ Vercel Analytics가 자동으로 활성화됩니다
- ✅ Clerk 인증이 정상 작동하는지 확인하세요
- ✅ 환경 변수가 올바르게 설정되었는지 확인하세요

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
