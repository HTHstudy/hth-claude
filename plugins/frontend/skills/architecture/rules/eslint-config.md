# ESLint 설정 템플릿

프로젝트에 아키텍처를 적용할 때 아래 ESLint 설정을 함께 추가한다.
프로젝트의 ESLint 버전에 맞는 형식을 사용한다.

## 적용하는 규칙

| 규칙 | 설명 | 차단 예시 |
|------|------|-----------|
| Slice 내부 접근 차단 | `@[layer]/*/*` 패턴 차단 | `import { x } from '@pages/home/utils'` |
| 레이어 방향 강제 | 하위 → 상위 레이어 import 차단 | shared에서 `import { x } from '@pages/home'` |
| 같은 레이어 alias 차단 | 같은 레이어 내부는 상대경로 강제 (sibling Slice cross-import 포함). **`shared`는 예외** — segment 분산 구조라 자기 alias 허용 | `src/app/client-layout.tsx`에서 `import { x } from '@app/_ui/footer'` |
| 상대경로 레이어 횡단 차단 | 다른 레이어 접근 시 alias 강제 | `import { x } from '../../shared/lib/utils'` |
| Named Export 강제 | default export 차단 (프레임워크 요구 파일 제외) | `export default function Page()` |
| 타입 import 강제 | 타입에 `type` 키워드 필수 | `import { Foo } from './types'` (타입인 경우) |
| 파일명 케밥 케이스 | 파일명을 kebab-case로 강제 | `myComponent.tsx` |

순환 import 금지([conventions.md §6](conventions.md#6-순환-의존-금지))는 이 템플릿에 넣지 않는다. [project-config.md#checkcycles](project-config.md#checkcycles)의 `check:cycles`가 검사한다.

> **주의:** ESLint `no-restricted-imports`는 파일별 override 시 기본 규칙을 덮어쓴다(merge가 아닌 replace). 따라서 각 레이어별 설정에 공통 패턴(`basePatterns`)을 반복 포함해야 한다. 아래 템플릿은 헬퍼 함수로 이를 처리한다.

## 필수 의존성

아래 패키지가 설치되어 있지 않으면 규칙을 적용하기 전에 설치한다. 이미 설치된 패키지는 건너뛴다.

| 패키지 | 용도 | 필요 버전 |
|--------|------|----------|
| `eslint-plugin-import` | `import/no-default-export` 규칙 | ^2.29 |
| `eslint-plugin-check-file` | 파일명 네이밍 규칙 (`check-file/filename-naming-convention`) | ^2.0 |
| `@typescript-eslint/eslint-plugin` | `consistent-type-imports` 규칙 | ^7.0 \|\| ^8.0 |
| `@typescript-eslint/parser` | TypeScript 파싱 | ^7.0 \|\| ^8.0 |
| `typescript-eslint` | Flat Config 전용 (9+) — 위 두 패키지를 통합 제공 | ^8.0 |

**감지 후 설치:**
1. `package.json`의 `devDependencies`에서 각 패키지 존재 여부를 확인한다
2. 미설치 패키지가 있으면 프로젝트의 패키지 매니저로 설치한다:
   - Flat Config (9+): `typescript-eslint` + `eslint-plugin-import` + `eslint-plugin-check-file`
   - Legacy Config (8): `@typescript-eslint/eslint-plugin` + `@typescript-eslint/parser` + `eslint-plugin-import` + `eslint-plugin-check-file`
3. **플러그인 미설치 상태로 규칙을 건너뛰지 않는다.** 설치 후 규칙을 적용한다.

## 버전별 템플릿

ESLint 버전을 감지한 후 **해당 템플릿만** 읽는다. 두 파일을 모두 읽지 않는다:

- `eslint.config.*` 존재 (`.js`, `.mjs`, `.cjs`, `.ts`, `.mts`, `.cts`) → **Flat Config (9+)**: [eslint-flat-config.md](eslint-flat-config.md)
- `.eslintrc.*` 존재 (`.js`, `.cjs`, `.json`, `.yml`, `.yaml`) → **Legacy Config (8)**: [eslint-legacy-config.md](eslint-legacy-config.md)

## 런타임 분리 도메인 (`shared/api`)

같은 백엔드를 브라우저와 서버(RSC)에서 부르는 도메인은 entrypoint가 둘이다(→ [shared-api-runtime-split.md](../layers/shared-api-runtime-split.md)). 기본 템플릿(`eslint-flat-config.md`·`eslint-legacy-config.md`)은 **이미 이 패턴을 쓴다.** 아래는 그 내용과 근거다.

```js
{
  group: [
    '@shared/api/*/*',
    '@shared/api/*/*/**',
    '!@shared/api/*/browser',
    '!@shared/api/*/server',
  ],
  message: '@shared/api/[domain] entrypoint(또는 browser·server)를 통해 접근하세요.',
}
```

**두 번째 공개 얼굴만 열고 내부는 그대로 막힌다.**

| 경로 | |
|---|---|
| `@shared/api/product` | 허용 |
| `@shared/api/product/browser` · `/server` | 허용 |
| `@shared/api/product/model` | 차단 |
| `@shared/api/product/browser/product-http-client` | 차단 |
| `@shared/api/product/server/endpoints/get-products` | 차단 |
| `@shared/api/base/errors` | 차단 |

> **함정 둘 — `no-restricted-imports`의 `group`은 gitignore 문법을 쓴다.**
>
> **① extglob이 동작하지 않는다.** `'@shared/api/*/!(browser|server)'`로 쓰면 `model`도 `base/errors`도 막히지 않는다. 부정은 **별도 항목**(`'!...'`)으로 넣어야 한다.
>
> **② 부정 패턴은 그 경로만이 아니라 하위 전체를 함께 연다.** `'@shared/api/*/*'`와 부정 둘만 두면 `@shared/api/product/browser/product-http-client`까지 허용된다. `'@shared/api/*/*/**'`를 함께 둬야 하위가 다시 막힌다. 두 positive 패턴의 순서는 결과에 영향이 없다.
>
> 둘 다 실제 ESLint로 확인했다(2026-09-14).

런타임 폴더명은 `browser`·`server`로 고정한다 — 이 패턴이 두 이름을 하드코딩한다.

## Next.js 프로젝트 추가 규칙

Next.js 프로젝트에서는 API route ↔ 아키텍처 레이어 간 import도 차단해야 한다. 위 템플릿의 레이어별 설정에 아래 override를 추가한다. 상세 배경은 [nextjs.md의 SKILL.md 규칙과의 차이 섹션](../integrations/nextjs.md#skillmd-규칙과의-차이)을 참조.

```js
// API route 파일에서 아키텍처 레이어 import 차단
{
  files: ['app/api/**/*.{ts,tsx,js,jsx}'],
  rules: {
    'no-restricted-imports': ['error', {
      patterns: [
        {
          group: [
            '@app', '@app/*', '@pages', '@pages/*', '@shared', '@shared/*',
            '@widgets', '@widgets/*', '@features', '@features/*', '@entities', '@entities/*',
          ],
          message: 'API route는 아키텍처 레이어를 import할 수 없습니다. 자체적으로 로직을 완결하세요.',
        },
      ],
    }],
  },
},
```

> 아키텍처 레이어 → API route 방향은 별도 차단 불필요. API route는 `src/` 밖(루트 `app/api/`)에 있어 path alias로 접근할 수 없고, 상대경로도 depth가 깊어 실질적으로 발생하지 않는다.

## 기존 ESLint 설정이 있는 프로젝트

기존 ESLint 규칙이 있으면 **전체 교체가 아닌 병합**으로 적용한다. 기존 규칙을 유실하지 않는다.

### 병합 절차

1. **기존 설정 확인**: ESLint 설정 파일(`eslint.config.*` 또는 `.eslintrc.*`)을 읽고, 기존 rules/extends/plugins/overrides를 파악한다.
2. **아키텍처 규칙만 추가**: 아래 3가지를 기존 설정에 병합한다. 기존 rules/extends/plugins는 그대로 유지한다.
   - `no-restricted-imports` — 레이어별 override (Flat Config: 별도 config 객체 추가, Legacy: overrides 배열에 추가)
   - `import/no-default-export` + default export 예외 파일 override
   - `@typescript-eslint/consistent-type-imports`
3. **충돌 처리**:
   - 기존 `no-restricted-imports`가 있으면 기존 patterns에 아키텍처 patterns를 **합친다** (replace 아님). **이미 동일한 pattern이 있으면 다시 추가하지 않는다 (dedup).**
   - `import/no-default-export`와 `consistent-type-imports`는 아키텍처 필수 규칙이다. 기존 설정이 `off`나 `warn`이면 `error`로 **덮어쓴다**
   - 기존 extends(`airbnb`, `next/core-web-vitals` 등)나 아키텍처와 무관한 플러그인/규칙은 그대로 유지한다. 단, 아키텍처 규칙이 extends보다 **뒤에** 위치하도록 배치하여 우선순위를 보장한다
4. **검증**: `yarn lint` (또는 프로젝트의 lint 명령)으로 기존 규칙과 아키텍처 규칙이 모두 동작하는지 확인한다.

> **새 프로젝트(create)**에서도 스캐폴딩 도구(Vite, create-next-app 등)가 ESLint 설정을 생성하므로 병합 절차를 따른다.

### 이전 템플릿을 적용한 프로젝트

이전 템플릿은 `'import/no-cycle': ['error', { maxDepth: Infinity }]`를 넣었다. 이 규칙이 남아 있으면 순환 검사를 옮긴다:

1. [project-config.md#checkcycles](project-config.md#checkcycles)에 따라 `check:cycles`를 추가하고 lint·typecheck와 같은 검증 단계에 넣는다.
2. ESLint 설정에서 `import/no-cycle`을 지운다. `eslint-plugin-import`는 `import/no-default-export`가 쓰므로 남긴다.
3. lint와 `check:cycles`를 모두 실행해 통과하는지 확인한다. 이전 규칙과 판정이 갈리는 두 경우는 [project-config.md#checkcycles](project-config.md#checkcycles)를 참조.

## 적용 시점

- **새 프로젝트 (create):** 프로젝트 생성 시 전체 템플릿 포함
- **기존 프로젝트 (migrate):** Phase 1의 4단계에서 위 병합 절차로 추가
- **자동 트리거 (architecture):** 스킬 로드 시 감지 → 사용자 동의 후 위 병합 절차로 추가
- 모든 레이어(선택 레이어 포함)의 규칙을 처음부터 포함한다. 해당 레이어 폴더가 없어도 규칙이 있으면 해가 없고, 나중에 도입 시 누락을 방지한다.
