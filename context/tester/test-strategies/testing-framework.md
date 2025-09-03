# 测试策略框架

## 测试金字塔

### 单元测试 (70%)
- **目标**: 测试单个函数或组件
- **工具**: Jest, Vitest, Testing Library
- **覆盖范围**: 业务逻辑、工具函数、组件行为

### 集成测试 (20%)
- **目标**: 测试组件间交互
- **工具**: Testing Library, MSW
- **覆盖范围**: API集成、数据流、用户流程

### 端到端测试 (10%)
- **目标**: 测试完整用户场景
- **工具**: Cypress, Playwright
- **覆盖范围**: 关键业务流程、跨浏览器兼容性

## 测试类型

### 功能测试
```javascript
// 组件渲染测试
test('should render user profile correctly', () => {
  render(<UserProfile user={mockUser} />);
  
  expect(screen.getByText(mockUser.name)).toBeInTheDocument();
  expect(screen.getByText(mockUser.email)).toBeInTheDocument();
});

// 交互测试
test('should handle form submission', async () => {
  const onSubmit = jest.fn();
  render(<ContactForm onSubmit={onSubmit} />);
  
  await userEvent.type(screen.getByLabelText(/name/i), 'John Doe');
  await userEvent.click(screen.getByRole('button', { name: /submit/i }));
  
  expect(onSubmit).toHaveBeenCalledWith({ name: 'John Doe' });
});
```

### 性能测试
```javascript
// 渲染性能测试
test('should render large list efficiently', () => {
  const startTime = performance.now();
  
  render(<ProductList products={generateMockProducts(1000)} />);
  
  const endTime = performance.now();
  expect(endTime - startTime).toBeLessThan(100); // 100ms内完成渲染
});
```

### 可访问性测试
```javascript
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

test('should have no accessibility violations', async () => {
  const { container } = render(<App />);
  const results = await axe(container);
  
  expect(results).toHaveNoViolations();
});
```

## 测试数据管理

### Mock数据工厂
```javascript
export const createMockUser = (overrides = {}) => ({
  id: faker.datatype.uuid(),
  name: faker.name.fullName(),
  email: faker.internet.email(),
  createdAt: faker.date.recent(),
  ...overrides,
});

export const createMockProduct = (overrides = {}) => ({
  id: faker.datatype.uuid(),
  name: faker.commerce.productName(),
  price: parseFloat(faker.commerce.price()),
  category: faker.commerce.department(),
  ...overrides,
});
```

### API Mock
```javascript
// 使用MSW进行API模拟
import { rest } from 'msw';

export const handlers = [
  rest.get('/api/users', (req, res, ctx) => {
    return res(
      ctx.status(200),
      ctx.json([
        createMockUser({ id: '1' }),
        createMockUser({ id: '2' }),
      ])
    );
  }),
  
  rest.post('/api/users', (req, res, ctx) => {
    const userData = req.body;
    return res(
      ctx.status(201),
      ctx.json(createMockUser(userData))
    );
  }),
];
```

## 测试环境配置

### 测试配置
```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/src/test/setup.js'],
  moduleNameMapping: {
    '\\.(css|less|scss)$': 'identity-obj-proxy',
    '\\.(jpg|jpeg|png|gif)$': '<rootDir>/src/test/__mocks__/fileMock.js',
  },
  collectCoverageFrom: [
    'src/**/*.{js,jsx,ts,tsx}',
    '!src/**/*.d.ts',
    '!src/test/**',
  ],
  coverageThreshold: {
    global: {
      branches: 70,
      functions: 70,
      lines: 70,
      statements: 70,
    },
  },
};
```

### 测试工具函数
```javascript
// test-utils.jsx
export const renderWithProviders = (
  ui,
  {
    preloadedState = {},
    store = setupStore(preloadedState),
    ...renderOptions
  } = {}
) => {
  function Wrapper({ children }) {
    return (
      <Provider store={store}>
        <BrowserRouter>
          {children}
        </BrowserRouter>
      </Provider>
    );
  }
  
  return { store, ...render(ui, { wrapper: Wrapper, ...renderOptions }) };
};
```

## 质量指标

### 覆盖率目标
- **行覆盖率**: > 80%
- **分支覆盖率**: > 70%
- **函数覆盖率**: > 80%
- **语句覆盖率**: > 80%

### 测试质量指标
- **测试执行时间**: < 30秒 (单元测试)
- **测试稳定性**: 成功率 > 95%
- **测试维护成本**: 低 (易于理解和修改)