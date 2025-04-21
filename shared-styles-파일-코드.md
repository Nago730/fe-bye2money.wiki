# 🎨 shared/styles 파일 코드

`shared/styles/` 디렉토리는 프로젝트의 전역 스타일과 테마 시스템을 구성합니다.  
아래는 각각의 구성 파일의 코드입니다.

---

## ✅ global.tsx

```ts
import { css, Global } from '@emotion/react';

const GlobalStyle = () => (
  <Global
    styles={css`
      @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css');

      @font-face {
        font-family: 'Chosunilbo_myungjo';
        src: url('https://fastly.jsdelivr.net/gh/projectnoonnu/noonfonts_one@1.0/Chosunilbo_myungjo.woff') format('woff');
        font-weight: normal;
        font-style: normal;
      }

      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      html, body {
        width: 100%;
        height: 100%;
        font-family: 'Pretendard', sans-serif;
        background-color: #FBFCFD;
        color: #000000;
      }

      button {
        border: none;
        background: none;
        cursor: pointer;
        font-family: inherit;
      }

      input, select, textarea {
        font-family: inherit;
      }

      a {
        color: inherit;
        text-decoration: none;
      }
    `}
  />
);

export default GlobalStyle;
```

---

## ✅ theme.ts

```ts
const theme = {
  fonts: {
    serif: 'Chosunilbo_myungjo, serif',
    semibold: 'Pretendard, sans-serif',
    light: 'Pretendard, sans-serif',
  },
  fontSizes: {
    large: '48px',
    medium: '24px',
    small: '16px',
    xSmall: '14px',
    xxSmall: '12px',
  },
  lineHeights: {
    large: '56px',
    medium: '32px',
    small: '24px',
    xSmall: '22px',
    xxSmall: '16px',
  },
  colors: {
    grayscale: {
      50: '#FFFFFF',
      100: '#FBFCFD',
      200: '#F1F4F8',
      300: '#777D84',
      400: '#000000',
    },
    pastel: {
      almondFrost: '#A28878',
      porsche: '#E39D5D',
      chenin: '#D7CA6B',
      caper: '#AACD7E',
      cruise: '#BCDFD3',
      onahu: '#C5E0EB',
      glacier: '#7DB7BF',
      seagull: '#79B2CA',
      jordyBlue: '#73A4D0',
      perano: '#A7B9E9',
      perfume: '#BDA6E1',
      lavenderPink: '#F0B0D3',
      amaranth: '#E93B5A',
      chestnut: '#C04646',
    },
    neutral: {
      surface: {
        default: '#F0F0F0',
      },
      text: {
        default: '#333333',
        weak: '#777777',
        revDefault: '#AAAAAA',
      },
      border: {
        default: '#DDDDDD',
      },
    },
    brand: {
      surface: {
        default: '#F0F0F0',
      },
      text: {
        income: '#79B2CA',
        expense: '#E93B5A',
      },
    },
  },
};

theme.typography = {
  serif48: {
    fontFamily: theme.fonts.serif,
    fontSize: theme.fontSizes.large,
    lineHeight: theme.lineHeights.large,
    fontWeight: 'normal',
  },
  serif24: {
    fontFamily: theme.fonts.serif,
    fontSize: theme.fontSizes.medium,
    lineHeight: theme.lineHeights.medium,
    fontWeight: 'normal',
  },
  serif16: {
    fontFamily: theme.fonts.serif,
    fontSize: theme.fontSizes.small,
    lineHeight: theme.lineHeights.small,
    fontWeight: 'normal',
  },
  semibold16: {
    fontFamily: theme.fonts.semibold,
    fontSize: theme.fontSizes.small,
    lineHeight: theme.lineHeights.small,
    fontWeight: '600',
  },
  semibold14: {
    fontFamily: theme.fonts.semibold,
    fontSize: theme.fontSizes.xSmall,
    lineHeight: theme.lineHeights.xSmall,
    fontWeight: '600',
  },
  semibold12: {
    fontFamily: theme.fonts.semibold,
    fontSize: theme.fontSizes.xxSmall,
    lineHeight: theme.lineHeights.xxSmall,
    fontWeight: '600',
  },
  light16: {
    fontFamily: theme.fonts.light,
    fontSize: theme.fontSizes.small,
    lineHeight: theme.lineHeights.small,
    fontWeight: '300',
  },
  light14: {
    fontFamily: theme.fonts.light,
    fontSize: theme.fontSizes.xSmall,
    lineHeight: theme.lineHeights.xSmall,
    fontWeight: '300',
  },
  light12: {
    fontFamily: theme.fonts.light,
    fontSize: theme.fontSizes.xxSmall,
    lineHeight: theme.lineHeights.xxSmall,
    fontWeight: '300',
  },
};

export default theme;
```

---

## ✅ theme.d.ts

```ts
import '@emotion/react';
import theme from './theme';

type ThemeType = typeof theme;

declare module '@emotion/react' {
  export interface Theme extends ThemeType {}
}
```