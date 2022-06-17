This page is a guide for developers.

# Frontend

## Declare components
Use Functional Components for defining components. Also you must adhere to the following rules:
1) use const function expression;
2) set default values for all optional variables (`enabled`, `variant`, `className`);
3) add interface for component (with name `IProps`)
4) if you need to pass props `children`, then use `React.PropsWithChildren<IProps>` to wrap your interface (otherwise use `IProps`)
5) use default export

Example:
```typescript
import React from "react";
 
interface IProps {
  enabled?: boolean;
  variant?: string;
  className?: string;
  style: React.CSSProperties;
  size: "sm" | "lg";
}
const Button: React.FC<React.PropsWithChildren<IProps>> = ({
  children,
  enabled = true,
  variant = "light",
  className = "",
  size,
  style,
}) => <div>...</div>;
 
export default Button;
```