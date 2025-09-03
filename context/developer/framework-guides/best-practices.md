# 开发最佳实践

## 代码组织

### 项目结构
```
src/
├── components/          # 可复用组件
│   ├── ui/             # 基础UI组件
│   └── business/       # 业务组件
├── pages/              # 页面组件
├── services/           # API服务
├── hooks/              # 自定义Hook
├── utils/              # 工具函数
├── types/              # TypeScript类型
├── constants/          # 常量定义
└── assets/             # 静态资源
```

### 命名规范
- **组件**: PascalCase (UserProfile.tsx)
- **Hook**: camelCase + use前缀 (useAuth.ts)
- **工具函数**: camelCase (formatDate.ts)
- **常量**: UPPER_SNAKE_CASE

## 性能优化

### 组件优化
```typescript
// 使用React.memo防止不必要的重渲染
const MyComponent = React.memo(({ data }) => {
  return <div>{data}</div>;
});

// 使用useMemo缓存计算结果
const expensiveValue = useMemo(() => {
  return heavyCalculation(data);
}, [data]);

// 使用useCallback缓存函数
const handleClick = useCallback(() => {
  doSomething(id);
}, [id]);
```

### 代码分割
```typescript
// 路由级代码分割
const HomePage = lazy(() => import('../pages/HomePage'));
const UserPage = lazy(() => import('../pages/UserPage'));

// 组件级代码分割
const HeavyComponent = lazy(() => import('../components/HeavyComponent'));
```

## 状态管理

### 状态分类
- **本地状态**: 使用useState
- **组件间状态**: 使用Context + useReducer
- **全局状态**: 使用Redux/Zustand
- **服务器状态**: 使用React Query/SWR

### 状态设计原则
```typescript
// 保持状态结构扁平
interface UserState {
  id: string;
  name: string;
  email: string;
  preferences: UserPreferences;
}

// 避免嵌套过深
interface BadState {
  user: {
    profile: {
      personal: {
        name: string; // 嵌套太深
      };
    };
  };
}
```

## 错误处理

### Error Boundary
```typescript
class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.log('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}
```

### API错误处理
```typescript
const useApiCall = () => {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(false);

  const fetchData = async () => {
    try {
      setLoading(true);
      setError(null);
      const response = await api.getData();
      setData(response.data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return { data, error, loading, fetchData };
};
```

## 安全实践

### 输入验证
```typescript
// 使用Zod进行运行时验证
const userSchema = z.object({
  name: z.string().min(1).max(50),
  email: z.string().email(),
  age: z.number().min(0).max(150),
});

const validateUser = (data: unknown) => {
  return userSchema.safeParse(data);
};
```

### XSS防护
```typescript
// 避免直接使用dangerouslySetInnerHTML
// 如果必须使用，先进行清理
import DOMPurify from 'dompurify';

const SafeHTML = ({ html }) => {
  const cleanHTML = DOMPurify.sanitize(html);
  return <div dangerouslySetInnerHTML={{ __html: cleanHTML }} />;
};
```