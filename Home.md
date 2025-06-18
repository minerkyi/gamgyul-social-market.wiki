<html>
<body>
<!--StartFragment--><html><head></head><body><h1>감귤마켓 프로젝트 Wiki 🍊</h1>
<h2>목차</h2>
<ol>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94">프로젝트 개요</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%ED%8C%80-%EA%B5%AC%EC%84%B1">팀 구성</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95">개발 환경 설정</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B5%AC%EC%A1%B0">프로젝트 구조</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%EA%B0%9C%EB%B0%9C-%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8">개발 가이드라인</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#git-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0">Git 워크플로우</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98">코딩 컨벤션</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%9E%91%EC%84%B1-%EA%B0%80%EC%9D%B4%EB%93%9C">컴포넌트 작성 가이드</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%EC%8A%A4%ED%83%80%EC%9D%BC%EB%A7%81-%EA%B0%80%EC%9D%B4%EB%93%9C">스타일링 가이드</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#api-%ED%86%B5%EC%8B%A0-%EA%B0%80%EC%9D%B4%EB%93%9C">API 통신 가이드</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%ED%85%8C%EC%8A%A4%ED%8C%85-%EA%B0%80%EC%9D%B4%EB%93%9C">테스팅 가이드</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%EB%B0%B0%ED%8F%AC-%EA%B0%80%EC%9D%B4%EB%93%9C">배포 가이드</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85">트러블슈팅</a></li>
<li><a href="https://github.com/minerkyi/gamgyul-social-market/wiki#%EC%9E%90%EC%A3%BC-%EB%AC%BB%EB%8A%94-%EC%A7%88%EB%AC%B8">자주 묻는 질문</a></li>
</ol>
<hr>
<h2>프로젝트 개요</h2>
<p><strong>감귤마켓</strong>은 React를 기반으로 한 온라인 마켓플레이스 프로젝트입니다.</p>
<h3>주요 기능</h3>
<ul>
<li>사용자 인증 (회원가입, 로그인)</li>
<li>상품 등록 및 관리</li>
<li>상품 검색 및 필터링</li>
<li>장바구니 및 주문 관리</li>
<li>사용자 프로필 관리</li>
<li>채팅 기능</li>
</ul>
<h3>기술 스택</h3>
<ul>
<li><strong>Frontend</strong>: React 18, TypeScript</li>
<li><strong>스타일링</strong>: Styled-components / CSS Modules</li>
<li><strong>상태관리</strong>: Redux Toolkit / Context API</li>
<li><strong>라우팅</strong>: React Router v6</li>
<li><strong>HTTP 클라이언트</strong>: Axios</li>
<li><strong>빌드 도구</strong>: Vite</li>
<li><strong>테스팅</strong>: Jest, React Testing Library</li>
</ul>
<hr>
<h2>팀 구성</h2>

역할 | 이름 | 담당 영역
-- | -- | --
팀장 | 김용일 | 상품 등록, 게시글 댓글 페이지, 게시글 작성 페이지
팀원 | 윤광석 | 사용자 프로필 페이지, 팔로워 / 팔로잉 목록, 내 프로필 수정
팀원 | 윤동령 | 로그인, 회원가입
팀원 | 우영기 | splash, 채팅 목록, 채팅방


<hr>
<h2>개발 환경 설정</h2>
<h3>1. 필수 설치 프로그램</h3>
<pre><code class="language-bash"># Node.js 18 이상 설치 확인
node --version

# npm 또는 yarn 설치 확인
npm --version
# 또는
yarn --version
</code></pre>
<h3>2. 프로젝트 클론 및 설정</h3>
<pre><code class="language-bash"># 저장소 클론
git clone https://github.com/your-team/citrus-market.git
cd citrus-market

# 의존성 설치
npm install
# 또는
yarn install

# 환경변수 설정
cp .env.example .env.local
# .env.local 파일을 열어 필요한 환경변수 설정

# 개발 서버 실행
npm run dev
# 또는
yarn dev
</code></pre>
<h3>3. VS Code 확장 프로그램 (권장)</h3>
<pre><code class="language-json">{
  "recommendations": [
    "bradlc.vscode-tailwindcss",
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "ms-vscode.vscode-typescript-next",
    "formulahendry.auto-rename-tag",
    "christian-kohler.path-intellisense"
  ]
}
</code></pre>
<h3>4. 개발 도구 설정</h3>
<p><strong>.vscode/settings.json</strong></p>
<pre><code class="language-json">{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.preferences.importModuleSpecifier": "relative"
}
</code></pre>
<hr>
<h2>프로젝트 구조</h2>
<pre><code>citrus-market/
├── public/
│   ├── icons/
│   └── images/
├── src/
│   ├── components/          # 재사용 가능한 컴포넌트
│   │   ├── common/         # 공통 컴포넌트
│   │   ├── forms/          # 폼 관련 컴포넌트
│   │   └── ui/             # UI 기본 컴포넌트
│   ├── pages/              # 페이지 컴포넌트
│   ├── hooks/              # 커스텀 훅
│   ├── services/           # API 서비스
│   ├── store/              # 상태 관리
│   ├── utils/              # 유틸리티 함수
│   ├── constants/          # 상수 정의
│   ├── types/              # TypeScript 타입 정의
│   ├── styles/             # 전역 스타일
│   └── assets/             # 정적 자원
├── tests/                  # 테스트 파일
├── docs/                   # 문서
└── config/                 # 설정 파일
</code></pre>
<hr>
<h2>개발 가이드라인</h2>
<h3>1. 개발 전 체크리스트</h3>
<ul>
<li>[ ] 이슈를 확인하고 브랜치를 생성했는가?</li>
<li>[ ] 개발 환경이 정상적으로 실행되는가?</li>
<li>[ ] 관련 문서를 읽어보았는가?</li>
<li>[ ] 다른 팀원과 중복 작업이 없는가?</li>
</ul>
<h3>2. 개발 과정</h3>
<ol>
<li><strong>이슈 확인</strong>: GitHub Issues에서 작업할 이슈를 확인</li>
<li><strong>브랜치 생성</strong>: 적절한 브랜치명으로 생성</li>
<li><strong>개발 진행</strong>: 코딩 컨벤션을 준수하며 개발</li>
<li><strong>테스트 작성</strong>: 가능한 경우 테스트 코드 작성</li>
<li><strong>코드 리뷰</strong>: PR 생성 후 팀원들의 리뷰 요청</li>
<li><strong>배포</strong>: 리뷰 완료 후 메인 브랜치에 병합</li>
</ol>
<h3>3. 개발 시 주의사항</h3>
<ul>
<li>혼자 결정하기 어려운 사항은 팀원과 상의</li>
<li>큰 변경사항은 사전에 논의 후 진행</li>
<li>코드 작성 전에 기존 코드 스타일을 확인</li>
<li>에러가 발생하면 즉시 팀원들과 공유</li>
</ul>
<hr>
<h2>Git 워크플로우</h2>
<h3>브랜치 전략</h3>
<pre><code>main (배포용)
├── develop (개발용)
    ├── feature/login (기능 개발)
    ├── feature/product-list
    ├── hotfix/urgent-bug (긴급 수정)
    └── release/v1.0.0 (릴리즈)
</code></pre>
<h3>브랜치 명명 규칙</h3>
<ul>
<li><code>feature/기능명</code>: 새로운 기능 개발</li>
<li><code>bugfix/버그설명</code>: 버그 수정</li>
<li><code>hotfix/긴급수정</code>: 긴급 버그 수정</li>
<li><code>refactor/리팩토링내용</code>: 코드 리팩토링</li>
<li><code>docs/문서내용</code>: 문서 수정</li>
</ul>
<h3>커밋 메시지 규칙</h3>
<pre><code>타입(범위): 제목

본문 (선택사항)

푸터 (선택사항)
</code></pre>
<p><strong>타입 종류:</strong></p>
<ul>
<li><code>feat</code>: 새로운 기능 추가</li>
<li><code>fix</code>: 버그 수정</li>
<li><code>docs</code>: 문서 수정</li>
<li><code>style</code>: 코드 스타일 변경 (기능 변경 없음)</li>
<li><code>refactor</code>: 코드 리팩토링</li>
<li><code>test</code>: 테스트 코드 추가/수정</li>
<li><code>chore</code>: 빌드 과정 또는 보조 기능(문서 생성기능 등) 수정</li>
</ul>
<p><strong>예시:</strong></p>
<pre><code>feat(auth): 로그인 기능 구현

- JWT 토큰 기반 인증 시스템 구현
- 로그인 폼 유효성 검사 추가
- 자동 로그인 기능 추가

Closes #123
</code></pre>
<h3>Git 사용법 (주니어 개발자용)</h3>
<pre><code class="language-bash"># 1. 최신 코드 가져오기
git checkout develop
git pull origin develop

# 2. 새 브랜치 생성
git checkout -b feature/product-card

# 3. 작업 후 커밋
git add .
git commit -m "feat(product): 상품 카드 컴포넌트 구현"

# 4. 원격 저장소에 푸시
git push origin feature/product-card

# 5. GitHub에서 Pull Request 생성
</code></pre>
<hr>
<h2>코딩 컨벤션</h2>
<h3>TypeScript 규칙</h3>
<pre><code class="language-typescript">// ✅ 좋은 예
interface User {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
}

const getUserById = async (userId: number): Promise&lt;User&gt; =&gt; {
  // 구현
};

// ❌ 나쁜 예
interface user {
  id: any;
  name: any;
}

function getUser(id) {
  // 구현
}
</code></pre>
<h3>네이밍 컨벤션</h3>
<pre><code class="language-typescript">// 컴포넌트: PascalCase
const ProductCard = () =&gt; {};

// 함수: camelCase
const calculateTotalPrice = () =&gt; {};

// 상수: SCREAMING_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com';

// 파일명: kebab-case
// product-card.tsx
// user-profile.tsx
</code></pre>
<h3>폴더 구조 규칙</h3>
<pre><code>components/
├── common/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   ├── Button.stories.tsx
│   │   └── index.ts
│   └── Modal/
pages/
├── auth/
│   ├── LoginPage.tsx
│   └── SignupPage.tsx
└── product/
    ├── ProductListPage.tsx
    └── ProductDetailPage.tsx
</code></pre>
<hr>
<h2>컴포넌트 작성 가이드</h2>
<h3>기본 템플릿</h3>
<pre><code class="language-typescript">import React from 'react';
import styled from 'styled-components';

interface ProductCardProps {
  id: number;
  name: string;
  price: number;
  imageUrl: string;
  onAddToCart?: (id: number) =&gt; void;
}

const ProductCard: React.FC&lt;ProductCardProps&gt; = ({
  id,
  name,
  price,
  imageUrl,
  onAddToCart
}) =&gt; {
  const handleAddToCart = () =&gt; {
    onAddToCart?.(id);
  };

  return (
    &lt;CardContainer&gt;
      &lt;ProductImage src={imageUrl} alt={name} /&gt;
      &lt;ProductInfo&gt;
        &lt;ProductName&gt;{name}&lt;/ProductName&gt;
        &lt;ProductPrice&gt;{price.toLocaleString()}원&lt;/ProductPrice&gt;
        &lt;AddToCartButton onClick={handleAddToCart}&gt;
          장바구니 담기
        &lt;/AddToCartButton&gt;
      &lt;/ProductInfo&gt;
    &lt;/CardContainer&gt;
  );
};

const CardContainer = styled.div`
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  transition: box-shadow 0.2s ease;

  &amp;:hover {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  }
`;

const ProductImage = styled.img`
  width: 100%;
  height: 200px;
  object-fit: cover;
`;

const ProductInfo = styled.div`
  padding: 16px;
`;

const ProductName = styled.h3`
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 8px;
`;

const ProductPrice = styled.p`
  font-size: 18px;
  font-weight: 700;
  color: #ff6b35;
  margin-bottom: 12px;
`;

const AddToCartButton = styled.button`
  width: 100%;
  padding: 8px 16px;
  background-color: #ff6b35;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;

  &amp;:hover {
    background-color: #e55a2b;
  }
`;

export default ProductCard;
</code></pre>
<h3>컴포넌트 작성 규칙</h3>
<ol>
<li><strong>Props 인터페이스 정의</strong>: 타입을 명확히 정의</li>
<li><strong>기본값 설정</strong>: 필요한 경우 defaultProps 사용</li>
<li><strong>이벤트 핸들러</strong>: handle 접두사 사용</li>
<li><strong>조건부 렌더링</strong>: 명확한 조건문 사용</li>
<li><strong>성능 최적화</strong>: 필요시 React.memo 사용</li>
</ol>
<hr>
<h2>스타일링 가이드</h2>
<h3>색상 팔레트</h3>
<pre><code class="language-typescript">// src/styles/colors.ts
export const colors = {
  primary: '#FF6B35',
  secondary: '#F7931E',
  success: '#28A745',
  danger: '#DC3545',
  warning: '#FFC107',
  info: '#17A2B8',
  light: '#F8F9FA',
  dark: '#343A40',
  white: '#FFFFFF',
  gray: {
    100: '#F8F9FA',
    200: '#E9ECEF',
    300: '#DEE2E6',
    400: '#CED4DA',
    500: '#ADB5BD',
    600: '#6C757D',
    700: '#495057',
    800: '#343A40',
    900: '#212529'
  }
} as const;
</code></pre>
<h3>브레이크포인트</h3>
<pre><code class="language-typescript">// src/styles/breakpoints.ts
export const breakpoints = {
  mobile: '480px',
  tablet: '768px',
  desktop: '1024px',
  wide: '1200px'
} as const;

export const media = {
  mobile: `@media (max-width: ${breakpoints.mobile})`,
  tablet: `@media (max-width: ${breakpoints.tablet})`,
  desktop: `@media (max-width: ${breakpoints.desktop})`,
  wide: `@media (min-width: ${breakpoints.wide})`
} as const;
</code></pre>
<h3>공통 스타일</h3>
<pre><code class="language-typescript">// src/styles/common.ts
import styled, { css } from 'styled-components';

export const Container = styled.div`
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;
`;

export const flexCenter = css`
  display: flex;
  justify-content: center;
  align-items: center;
`;

export const Button = styled.button&lt;{ variant?: 'primary' | 'secondary' }&gt;`
  padding: 12px 24px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s ease;

  ${({ variant = 'primary' }) =&gt;
    variant === 'primary' &amp;&amp;
    css`
      background-color: ${colors.primary};
      color: white;

      &amp;:hover {
        background-color: #e55a2b;
      }
    `}

  ${({ variant }) =&gt;
    variant === 'secondary' &amp;&amp;
    css`
      background-color: transparent;
      color: ${colors.primary};
      border: 1px solid ${colors.primary};

      &amp;:hover {
        background-color: ${colors.primary};
        color: white;
      }
    `}
`;
</code></pre>
<hr>
<h2>API 통신 가이드</h2>
<h3>API 서비스 구조</h3>
<pre><code class="language-typescript">// src/services/api.ts
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_BASE_URL || 'http://localhost:3001';

export const apiClient = axios.create({
  baseURL: API_BASE_URL,
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// 요청 인터셉터
apiClient.interceptors.request.use(
  (config) =&gt; {
    const token = localStorage.getItem('accessToken');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) =&gt; {
    return Promise.reject(error);
  }
);

// 응답 인터셉터
apiClient.interceptors.response.use(
  (response) =&gt; response,
  (error) =&gt; {
    if (error.response?.status === 401) {
      // 토큰 만료 처리
      localStorage.removeItem('accessToken');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
</code></pre>
<h3>API 서비스 클래스</h3>
<pre><code class="language-typescript">// src/services/productService.ts
import { apiClient } from './api';
import { Product, CreateProductDto } from '../types/product';

export class ProductService {
  static async getProducts(page = 1, limit = 10): Promise&lt;Product[]&gt; {
    try {
      const response = await apiClient.get('/products', {
        params: { page, limit }
      });
      return response.data;
    } catch (error) {
      console.error('Failed to fetch products:', error);
      throw error;
    }
  }

  static async getProductById(id: number): Promise&lt;Product&gt; {
    try {
      const response = await apiClient.get(`/products/${id}`);
      return response.data;
    } catch (error) {
      console.error(`Failed to fetch product ${id}:`, error);
      throw error;
    }
  }

  static async createProduct(productData: CreateProductDto): Promise&lt;Product&gt; {
    try {
      const response = await apiClient.post('/products', productData);
      return response.data;
    } catch (error) {
      console.error('Failed to create product:', error);
      throw error;
    }
  }
}
</code></pre>
<h3>커스텀 훅으로 API 사용</h3>
<pre><code class="language-typescript">// src/hooks/useProducts.ts
import { useState, useEffect } from 'react';
import { ProductService } from '../services/productService';
import { Product } from '../types/product';

export const useProducts = () =&gt; {
  const [products, setProducts] = useState&lt;Product[]&gt;([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState&lt;string | null&gt;(null);

  useEffect(() =&gt; {
    const fetchProducts = async () =&gt; {
      try {
        setLoading(true);
        const data = await ProductService.getProducts();
        setProducts(data);
      } catch (err) {
        setError('상품을 불러오는데 실패했습니다.');
      } finally {
        setLoading(false);
      }
    };

    fetchProducts();
  }, []);

  return { products, loading, error };
};
</code></pre>
<hr>
<h2>테스팅 가이드</h2>
<h3>테스트 파일 구조</h3>
<pre><code class="language-typescript">// src/components/ProductCard/ProductCard.test.tsx
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import '@testing-library/jest-dom';
import ProductCard from './ProductCard';

const mockProduct = {
  id: 1,
  name: '테스트 상품',
  price: 10000,
  imageUrl: 'test-image.jpg'
};

describe('ProductCard', () =&gt; {
  it('상품 정보를 올바르게 렌더링한다', () =&gt; {
    render(&lt;ProductCard {...mockProduct} /&gt;);
    
    expect(screen.getByText('테스트 상품')).toBeInTheDocument();
    expect(screen.getByText('10,000원')).toBeInTheDocument();
    expect(screen.getByAltText('테스트 상품')).toBeInTheDocument();
  });

  it('장바구니 버튼 클릭 시 콜백이 호출된다', () =&gt; {
    const mockOnAddToCart = jest.fn();
    render(&lt;ProductCard {...mockProduct} onAddToCart={mockOnAddToCart} /&gt;);
    
    const addButton = screen.getByText('장바구니 담기');
    fireEvent.click(addButton);
    
    expect(mockOnAddToCart).toHaveBeenCalledWith(1);
  });
});
</code></pre>
<h3>테스트 작성 규칙</h3>
<ol>
<li><strong>테스트 파일명</strong>: <code>ComponentName.test.tsx</code></li>
<li><strong>describe 블록</strong>: 컴포넌트/함수명으로 그룹핑</li>
<li><strong>it 블록</strong>: 한국어로 명확한 테스트 케이스 설명</li>
<li><strong>AAA 패턴</strong>: Arrange, Act, Assert 순서로 작성</li>
</ol>
<hr>
<h2>배포 가이드</h2>
<h3>환경 변수 설정</h3>
<pre><code class="language-bash"># .env.production
REACT_APP_API_BASE_URL=https://api.citrusmarket.com
REACT_APP_ENV=production
</code></pre>
<h3>빌드 및 배포</h3>
<pre><code class="language-bash"># 프로덕션 빌드
npm run build

# 빌드 결과 미리보기
npm run preview

# 정적 파일 서버에 배포
# build/ 폴더의 내용을 서버에 업로드
</code></pre>
<hr>
<h2>트러블슈팅</h2>
<h3>자주 발생하는 문제들</h3>
<h4>1. 개발 서버가 실행되지 않을 때</h4>
<pre><code class="language-bash"># 포트 충돌 확인
lsof -ti:3000
kill -9 [PID]

# 노드 모듈 재설치
rm -rf node_modules package-lock.json
npm install
</code></pre>
<h4>2. 타입스크립트 에러</h4>
<pre><code class="language-typescript">// Property does not exist on type 에러
// 타입 정의 확인 및 인터페이스 수정 필요

interface User {
  id: number;
  name: string;
  // email 속성이 누락된 경우
  email?: string; // 선택적 속성으로 추가
}
</code></pre>
<h4>3. 스타일이 적용되지 않을 때</h4>
<pre><code class="language-typescript">// styled-components ThemeProvider 확인
import { ThemeProvider } from 'styled-components';
import theme from './styles/theme';

function App() {
  return (
    &lt;ThemeProvider theme={theme}&gt;
      {/* 컴포넌트들 */}
    &lt;/ThemeProvider&gt;
  );
}
</code></pre>
<h3>에러 해결 과정</h3>
<ol>
<li><strong>에러 메시지 확인</strong>: 콘솔에서 정확한 에러 내용 파악</li>
<li><strong>공식 문서 확인</strong>: React, TypeScript 등 공식 문서 참조</li>
<li><strong>팀원과 상의</strong>: 혼자 해결이 어려운 경우 즉시 공유</li>
<li><strong>이슈 등록</strong>: GitHub Issues에 상세한 에러 정보와 함께 등록</li>
</ol>
<hr>
<h2>자주 묻는 질문</h2>
<h3>Q1: 새로운 페이지를 추가하려면 어떻게 해야 하나요?</h3>
<ol>
<li><code>src/pages/</code> 폴더에 새 폴더 생성</li>
<li>페이지 컴포넌트 작성</li>
<li><code>src/App.tsx</code>에서 라우트 추가</li>
<li>네비게이션 메뉴에 링크 추가</li>
</ol>
<h3>Q2: 전역 상태를 추가하려면?</h3>
<ol>
<li><code>src/store/</code> 폴더에 slice 파일 생성</li>
<li><code>store/index.ts</code>에 reducer 추가</li>
<li>컴포넌트에서 <code>useSelector</code>, <code>useDispatch</code> 사용</li>
</ol>
<h3>Q3: API 엔드포인트가 변경되었을 때?</h3>
<ol>
<li>환경변수 파일 수정 (<code>.env</code>)</li>
<li>서비스 클래스의 URL 확인</li>
<li>팀원들에게 변경사항 공유</li>
</ol>
<h3>Q4: 컴포넌트를 재사용 가능하게 만들려면?</h3>
<ol>
<li>Props 인터페이스를 유연하게 설계</li>
<li>선택적 props와 기본값 활용</li>
<li><code>src/components/common/</code>에 배치</li>
<li>Storybook으로 문서화 (선택사항)</li>
</ol>
<hr>
<h2>연락처 및 리소스</h2>
<h3>팀 연락처</h3>
<ul>
<li><strong>팀장</strong>: [연락처]</li>
<li><strong>개발 문의</strong>: [이메일]</li>
<li><strong>긴급 상황</strong>: [전화번호]</li>
</ul>
<h3>유용한 링크</h3>
<ul>
<li><a href="https://github.com/your-team/citrus-market">GitHub Repository</a></li>
<li><a href="https://figma.com/...">Figma 디자인</a></li>
<li><a href="https://api-docs.citrusmarket.com/">API 문서</a></li>
<li><a href="https://citrusmarket.com/">배포 사이트</a></li>
</ul>
<h3>학습 자료</h3>
<ul>
<li><a href="https://react.dev/">React 공식 문서</a></li>
<li><a href="https://www.typescriptlang.org/docs/">TypeScript 핸드북</a></li>
<li><a href="https://git-scm.com/doc">Git 사용법</a></li>
</ul>
<hr>
<p><em>이 문서는 지속적으로 업데이트됩니다. 개선사항이나 추가할 내용이 있다면 언제든지 제안해주세요!</em></p></body></html><!--EndFragment-->
</body>
</html># 감귤마켓 프로젝트 Wiki 🍊

## 목차
1. [[프로젝트 개요](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)](#프로젝트-개요)
2. [[팀 구성](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%ED%8C%80-%EA%B5%AC%EC%84%B1)](#팀-구성)
3. [[개발 환경 설정](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95)](#개발-환경-설정)
4. [[프로젝트 구조](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B5%AC%EC%A1%B0)](#프로젝트-구조)
5. [[개발 가이드라인](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%EA%B0%9C%EB%B0%9C-%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8)](#개발-가이드라인)
6. [[Git 워크플로우](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#git-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0)](#git-워크플로우)
7. [[코딩 컨벤션](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98)](#코딩-컨벤션)
8. [[컴포넌트 작성 가이드](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%9E%91%EC%84%B1-%EA%B0%80%EC%9D%B4%EB%93%9C)](#컴포넌트-작성-가이드)
9. [[스타일링 가이드](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%EC%8A%A4%ED%83%80%EC%9D%BC%EB%A7%81-%EA%B0%80%EC%9D%B4%EB%93%9C)](#스타일링-가이드)
10. [[API 통신 가이드](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#api-%ED%86%B5%EC%8B%A0-%EA%B0%80%EC%9D%B4%EB%93%9C)](#api-통신-가이드)
11. [[테스팅 가이드](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%ED%85%8C%EC%8A%A4%ED%8C%85-%EA%B0%80%EC%9D%B4%EB%93%9C)](#테스팅-가이드)
12. [[배포 가이드](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%EB%B0%B0%ED%8F%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)](#배포-가이드)
13. [[트러블슈팅](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](#트러블슈팅)
14. [[자주 묻는 질문](https://claude.ai/chat/2f435b7e-b24a-4406-926a-ebcfd1c16267#%EC%9E%90%EC%A3%BC-%EB%AC%BB%EB%8A%94-%EC%A7%88%EB%AC%B8)](#자주-묻는-질문)

---

## 프로젝트 개요

**감귤마켓**은 React를 기반으로 한 온라인 마켓플레이스 프로젝트입니다.

### 주요 기능
- 사용자 인증 (회원가입, 로그인)
- 상품 등록 및 관리
- 상품 검색 및 필터링
- 장바구니 및 주문 관리
- 사용자 프로필 관리
- 채팅 기능

### 기술 스택
- **Frontend**: React 18, TypeScript
- **스타일링**: Styled-components / CSS Modules
- **상태관리**: Redux Toolkit / Context API
- **라우팅**: React Router v6
- **HTTP 클라이언트**: Axios
- **빌드 도구**: Vite
- **테스팅**: Jest, React Testing Library

---

## 팀 구성

| 역할 | 이름 | 담당 영역 |
|------|------|-----------|
| 팀장 | [이름] | 프로젝트 관리, 아키텍처 설계 |
| 프론트엔드 | [이름] | UI/UX 구현, 컴포넌트 개발 |
| 프론트엔드 | [이름] | 상태관리, API 연동 |
| 주니어 개발자 | [이름] | 기본 컴포넌트, 스타일링 |

---

## 개발 환경 설정

### 1. 필수 설치 프로그램

```bash
# Node.js 18 이상 설치 확인
node --version

# npm 또는 yarn 설치 확인
npm --version
# 또는
yarn --version
```

### 2. 프로젝트 클론 및 설정

```bash
# 저장소 클론
git clone https://github.com/your-team/citrus-market.git
cd citrus-market

# 의존성 설치
npm install
# 또는
yarn install

# 환경변수 설정
cp .env.example .env.local
# .env.local 파일을 열어 필요한 환경변수 설정

# 개발 서버 실행
npm run dev
# 또는
yarn dev
```

### 3. VS Code 확장 프로그램 (권장)

```json
{
  "recommendations": [
    "bradlc.vscode-tailwindcss",
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "ms-vscode.vscode-typescript-next",
    "formulahendry.auto-rename-tag",
    "christian-kohler.path-intellisense"
  ]
}
```

### 4. 개발 도구 설정

**.vscode/settings.json**
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.preferences.importModuleSpecifier": "relative"
}
```

---

## 프로젝트 구조

```
citrus-market/
├── public/
│   ├── icons/
│   └── images/
├── src/
│   ├── components/          # 재사용 가능한 컴포넌트
│   │   ├── common/         # 공통 컴포넌트
│   │   ├── forms/          # 폼 관련 컴포넌트
│   │   └── ui/             # UI 기본 컴포넌트
│   ├── pages/              # 페이지 컴포넌트
│   ├── hooks/              # 커스텀 훅
│   ├── services/           # API 서비스
│   ├── store/              # 상태 관리
│   ├── utils/              # 유틸리티 함수
│   ├── constants/          # 상수 정의
│   ├── types/              # TypeScript 타입 정의
│   ├── styles/             # 전역 스타일
│   └── assets/             # 정적 자원
├── tests/                  # 테스트 파일
├── docs/                   # 문서
└── config/                 # 설정 파일
```

---

## 개발 가이드라인

### 1. 개발 전 체크리스트

- [ ] 이슈를 확인하고 브랜치를 생성했는가?
- [ ] 개발 환경이 정상적으로 실행되는가?
- [ ] 관련 문서를 읽어보았는가?
- [ ] 다른 팀원과 중복 작업이 없는가?

### 2. 개발 과정

1. **이슈 확인**: GitHub Issues에서 작업할 이슈를 확인
2. **브랜치 생성**: 적절한 브랜치명으로 생성
3. **개발 진행**: 코딩 컨벤션을 준수하며 개발
4. **테스트 작성**: 가능한 경우 테스트 코드 작성
5. **코드 리뷰**: PR 생성 후 팀원들의 리뷰 요청
6. **배포**: 리뷰 완료 후 메인 브랜치에 병합

### 3. 개발 시 주의사항

- 혼자 결정하기 어려운 사항은 팀원과 상의
- 큰 변경사항은 사전에 논의 후 진행
- 코드 작성 전에 기존 코드 스타일을 확인
- 에러가 발생하면 즉시 팀원들과 공유

---

## Git 워크플로우

### 브랜치 전략

```
main (배포용)
├── develop (개발용)
    ├── feature/login (기능 개발)
    ├── feature/product-list
    ├── hotfix/urgent-bug (긴급 수정)
    └── release/v1.0.0 (릴리즈)
```

### 브랜치 명명 규칙

- `feature/기능명`: 새로운 기능 개발
- `bugfix/버그설명`: 버그 수정
- `hotfix/긴급수정`: 긴급 버그 수정
- `refactor/리팩토링내용`: 코드 리팩토링
- `docs/문서내용`: 문서 수정

### 커밋 메시지 규칙

```
타입(범위): 제목

본문 (선택사항)

푸터 (선택사항)
```

**타입 종류:**
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 스타일 변경 (기능 변경 없음)
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드 추가/수정
- `chore`: 빌드 과정 또는 보조 기능(문서 생성기능 등) 수정

**예시:**
```
feat(auth): 로그인 기능 구현

- JWT 토큰 기반 인증 시스템 구현
- 로그인 폼 유효성 검사 추가
- 자동 로그인 기능 추가

Closes #123
```

### Git 사용법 (주니어 개발자용)

```bash
# 1. 최신 코드 가져오기
git checkout develop
git pull origin develop

# 2. 새 브랜치 생성
git checkout -b feature/product-card

# 3. 작업 후 커밋
git add .
git commit -m "feat(product): 상품 카드 컴포넌트 구현"

# 4. 원격 저장소에 푸시
git push origin feature/product-card

# 5. GitHub에서 Pull Request 생성
```

---

## 코딩 컨벤션

### TypeScript 규칙

```typescript
// ✅ 좋은 예
interface User {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
}

const getUserById = async (userId: number): Promise<User> => {
  // 구현
};

// ❌ 나쁜 예
interface user {
  id: any;
  name: any;
}

function getUser(id) {
  // 구현
}
```

### 네이밍 컨벤션

```typescript
// 컴포넌트: PascalCase
const ProductCard = () => {};

// 함수: camelCase
const calculateTotalPrice = () => {};

// 상수: SCREAMING_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com';

// 파일명: kebab-case
// product-card.tsx
// user-profile.tsx
```

### 폴더 구조 규칙

```
components/
├── common/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   ├── Button.stories.tsx
│   │   └── index.ts
│   └── Modal/
pages/
├── auth/
│   ├── LoginPage.tsx
│   └── SignupPage.tsx
└── product/
    ├── ProductListPage.tsx
    └── ProductDetailPage.tsx
```

---

## 컴포넌트 작성 가이드

### 기본 템플릿

```typescript
import React from 'react';
import styled from 'styled-components';

interface ProductCardProps {
  id: number;
  name: string;
  price: number;
  imageUrl: string;
  onAddToCart?: (id: number) => void;
}

const ProductCard: React.FC<ProductCardProps> = ({
  id,
  name,
  price,
  imageUrl,
  onAddToCart
}) => {
  const handleAddToCart = () => {
    onAddToCart?.(id);
  };

  return (
    <CardContainer>
      <ProductImage src={imageUrl} alt={name} />
      <ProductInfo>
        <ProductName>{name}</ProductName>
        <ProductPrice>{price.toLocaleString()}원</ProductPrice>
        <AddToCartButton onClick={handleAddToCart}>
          장바구니 담기
        </AddToCartButton>
      </ProductInfo>
    </CardContainer>
  );
};

const CardContainer = styled.div`
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  transition: box-shadow 0.2s ease;

  &:hover {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  }
`;

const ProductImage = styled.img`
  width: 100%;
  height: 200px;
  object-fit: cover;
`;

const ProductInfo = styled.div`
  padding: 16px;
`;

const ProductName = styled.h3`
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 8px;
`;

const ProductPrice = styled.p`
  font-size: 18px;
  font-weight: 700;
  color: #ff6b35;
  margin-bottom: 12px;
`;

const AddToCartButton = styled.button`
  width: 100%;
  padding: 8px 16px;
  background-color: #ff6b35;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;

  &:hover {
    background-color: #e55a2b;
  }
`;

export default ProductCard;
```

### 컴포넌트 작성 규칙

1. **Props 인터페이스 정의**: 타입을 명확히 정의
2. **기본값 설정**: 필요한 경우 defaultProps 사용
3. **이벤트 핸들러**: handle 접두사 사용
4. **조건부 렌더링**: 명확한 조건문 사용
5. **성능 최적화**: 필요시 React.memo 사용

---

## 스타일링 가이드

### 색상 팔레트

```typescript
// src/styles/colors.ts
export const colors = {
  primary: '#FF6B35',
  secondary: '#F7931E',
  success: '#28A745',
  danger: '#DC3545',
  warning: '#FFC107',
  info: '#17A2B8',
  light: '#F8F9FA',
  dark: '#343A40',
  white: '#FFFFFF',
  gray: {
    100: '#F8F9FA',
    200: '#E9ECEF',
    300: '#DEE2E6',
    400: '#CED4DA',
    500: '#ADB5BD',
    600: '#6C757D',
    700: '#495057',
    800: '#343A40',
    900: '#212529'
  }
} as const;
```

### 브레이크포인트

```typescript
// src/styles/breakpoints.ts
export const breakpoints = {
  mobile: '480px',
  tablet: '768px',
  desktop: '1024px',
  wide: '1200px'
} as const;

export const media = {
  mobile: `@media (max-width: ${breakpoints.mobile})`,
  tablet: `@media (max-width: ${breakpoints.tablet})`,
  desktop: `@media (max-width: ${breakpoints.desktop})`,
  wide: `@media (min-width: ${breakpoints.wide})`
} as const;
```

### 공통 스타일

```typescript
// src/styles/common.ts
import styled, { css } from 'styled-components';

export const Container = styled.div`
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;
`;

export const flexCenter = css`
  display: flex;
  justify-content: center;
  align-items: center;
`;

export const Button = styled.button<{ variant?: 'primary' | 'secondary' }>`
  padding: 12px 24px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s ease;

  ${({ variant = 'primary' }) =>
    variant === 'primary' &&
    css`
      background-color: ${colors.primary};
      color: white;

      &:hover {
        background-color: #e55a2b;
      }
    `}

  ${({ variant }) =>
    variant === 'secondary' &&
    css`
      background-color: transparent;
      color: ${colors.primary};
      border: 1px solid ${colors.primary};

      &:hover {
        background-color: ${colors.primary};
        color: white;
      }
    `}
`;
```

---

## API 통신 가이드

### API 서비스 구조

```typescript
// src/services/api.ts
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_BASE_URL || 'http://localhost:3001';

export const apiClient = axios.create({
  baseURL: API_BASE_URL,
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// 요청 인터셉터
apiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('accessToken');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// 응답 인터셉터
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // 토큰 만료 처리
      localStorage.removeItem('accessToken');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

### API 서비스 클래스

```typescript
// src/services/productService.ts
import { apiClient } from './api';
import { Product, CreateProductDto } from '../types/product';

export class ProductService {
  static async getProducts(page = 1, limit = 10): Promise<Product[]> {
    try {
      const response = await apiClient.get('/products', {
        params: { page, limit }
      });
      return response.data;
    } catch (error) {
      console.error('Failed to fetch products:', error);
      throw error;
    }
  }

  static async getProductById(id: number): Promise<Product> {
    try {
      const response = await apiClient.get(`/products/${id}`);
      return response.data;
    } catch (error) {
      console.error(`Failed to fetch product ${id}:`, error);
      throw error;
    }
  }

  static async createProduct(productData: CreateProductDto): Promise<Product> {
    try {
      const response = await apiClient.post('/products', productData);
      return response.data;
    } catch (error) {
      console.error('Failed to create product:', error);
      throw error;
    }
  }
}
```

### 커스텀 훅으로 API 사용

```typescript
// src/hooks/useProducts.ts
import { useState, useEffect } from 'react';
import { ProductService } from '../services/productService';
import { Product } from '../types/product';

export const useProducts = () => {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchProducts = async () => {
      try {
        setLoading(true);
        const data = await ProductService.getProducts();
        setProducts(data);
      } catch (err) {
        setError('상품을 불러오는데 실패했습니다.');
      } finally {
        setLoading(false);
      }
    };

    fetchProducts();
  }, []);

  return { products, loading, error };
};
```

---

## 테스팅 가이드

### 테스트 파일 구조

```typescript
// src/components/ProductCard/ProductCard.test.tsx
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import '@testing-library/jest-dom';
import ProductCard from './ProductCard';

const mockProduct = {
  id: 1,
  name: '테스트 상품',
  price: 10000,
  imageUrl: 'test-image.jpg'
};

describe('ProductCard', () => {
  it('상품 정보를 올바르게 렌더링한다', () => {
    render(<ProductCard {...mockProduct} />);
    
    expect(screen.getByText('테스트 상품')).toBeInTheDocument();
    expect(screen.getByText('10,000원')).toBeInTheDocument();
    expect(screen.getByAltText('테스트 상품')).toBeInTheDocument();
  });

  it('장바구니 버튼 클릭 시 콜백이 호출된다', () => {
    const mockOnAddToCart = jest.fn();
    render(<ProductCard {...mockProduct} onAddToCart={mockOnAddToCart} />);
    
    const addButton = screen.getByText('장바구니 담기');
    fireEvent.click(addButton);
    
    expect(mockOnAddToCart).toHaveBeenCalledWith(1);
  });
});
```

### 테스트 작성 규칙

1. **테스트 파일명**: `ComponentName.test.tsx`
2. **describe 블록**: 컴포넌트/함수명으로 그룹핑
3. **it 블록**: 한국어로 명확한 테스트 케이스 설명
4. **AAA 패턴**: Arrange, Act, Assert 순서로 작성

---

## 배포 가이드

### 환경 변수 설정

```bash
# .env.production
REACT_APP_API_BASE_URL=https://api.citrusmarket.com
REACT_APP_ENV=production
```

### 빌드 및 배포

```bash
# 프로덕션 빌드
npm run build

# 빌드 결과 미리보기
npm run preview

# 정적 파일 서버에 배포
# build/ 폴더의 내용을 서버에 업로드
```

---

## 트러블슈팅

### 자주 발생하는 문제들

#### 1. 개발 서버가 실행되지 않을 때

```bash
# 포트 충돌 확인
lsof -ti:3000
kill -9 [PID]

# 노드 모듈 재설치
rm -rf node_modules package-lock.json
npm install
```

#### 2. 타입스크립트 에러

```typescript
// Property does not exist on type 에러
// 타입 정의 확인 및 인터페이스 수정 필요

interface User {
  id: number;
  name: string;
  // email 속성이 누락된 경우
  email?: string; // 선택적 속성으로 추가
}
```

#### 3. 스타일이 적용되지 않을 때

```typescript
// styled-components ThemeProvider 확인
import { ThemeProvider } from 'styled-components';
import theme from './styles/theme';

function App() {
  return (
    <ThemeProvider theme={theme}>
      {/* 컴포넌트들 */}
    </ThemeProvider>
  );
}
```

### 에러 해결 과정

1. **에러 메시지 확인**: 콘솔에서 정확한 에러 내용 파악
2. **공식 문서 확인**: React, TypeScript 등 공식 문서 참조
3. **팀원과 상의**: 혼자 해결이 어려운 경우 즉시 공유
4. **이슈 등록**: GitHub Issues에 상세한 에러 정보와 함께 등록

---

## 자주 묻는 질문

### Q1: 새로운 페이지를 추가하려면 어떻게 해야 하나요?

1. `src/pages/` 폴더에 새 폴더 생성
2. 페이지 컴포넌트 작성
3. `src/App.tsx`에서 라우트 추가
4. 네비게이션 메뉴에 링크 추가

### Q2: 전역 상태를 추가하려면?

1. `src/store/` 폴더에 slice 파일 생성
2. `store/index.ts`에 reducer 추가
3. 컴포넌트에서 `useSelector`, `useDispatch` 사용

### Q3: API 엔드포인트가 변경되었을 때?

1. 환경변수 파일 수정 (`.env`)
2. 서비스 클래스의 URL 확인
3. 팀원들에게 변경사항 공유

### Q4: 컴포넌트를 재사용 가능하게 만들려면?

1. Props 인터페이스를 유연하게 설계
2. 선택적 props와 기본값 활용
3. `src/components/common/`에 배치
4. Storybook으로 문서화 (선택사항)

---

## 연락처 및 리소스

### 팀 연락처
- **팀장**: [연락처]
- **개발 문의**: [이메일]
- **긴급 상황**: [전화번호]

### 유용한 링크
- [[GitHub Repository](https://github.com/your-team/citrus-market)](https://github.com/your-team/citrus-market)
- [[Figma 디자인](https://figma.com/...)](https://figma.com/...)
- [[API 문서](https://api-docs.citrusmarket.com/)](https://api-docs.citrusmarket.com)
- [[배포 사이트](https://citrusmarket.com/)](https://citrusmarket.com)

### 학습 자료
- [[React 공식 문서](https://react.dev/)](https://react.dev)
- [[TypeScript 핸드북](https://www.typescriptlang.org/docs/)](https://www.typescriptlang.org/docs/)
- [[Git 사용법](https://git-scm.com/doc)](https://git-scm.com/doc)

---

*이 문서는 지속적으로 업데이트됩니다. 개선사항이나 추가할 내용이 있다면 언제든지 제안해주세요!*