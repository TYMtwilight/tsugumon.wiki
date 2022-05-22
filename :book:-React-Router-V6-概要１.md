## Window オブジェクト

> Windowオブジェクトはグローバル オブジェクトです。そしてすべての[グローバル変数](https://so-zou.jp/web-app/tech/programming/javascript/grammar/variable/#global-variable)は、Windowオブジェクトのプロパティとなります。
> つまり、
> `var a = 0;`
> とグローバル変数を定義することと、
> `window.a = 0;`
> とすることは同義です。

Windowオブジェクトは、JavaScriptの中で、最上位の階層にあるオブジェクトです。
すべてのオブジェクトはWindowオブジェクトのプロパティに過ぎません。

## createRoot
``` typescript
createRoot(container[, options]);
```
> 指定されたコンテナに対して React ルートを作成し、そのルートを返します。このルートは、render を使って React 要素を DOM にレンダリングするために使用できます。

``` typescript
import ReactDOM from "react-dom/client";
import App from "./App";

const root = ReactDOM.createRoot(
  document.getElementById("root")
);
root.render(<App />);
```

## BrowserRouter
> BrowserRouterは、WebブラウザでReact Routerを動作させるための推奨インターフェースです。

```typescript
declare function BrowserRouter(
  props: BrowserRouterProps
): React.ReactElement;

interface BrowserRouterProps {
  basename?: string;
  children?: React.ReactNode;
  window?: Window;
}
```

``` typescript
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";

const root = ReactDOM.createRoot(
  document.getElementById("root")
);
root.render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

## Link

``` typescript
declare function Link(props: LinkProps): React.ReactElement;

interface LinkProps
  extends Omit<
    React.AnchorHTMLAttributes<HTMLAnchorElement>,
    "href"
  > {
  replace?: boolean;
  state?: any;
  to: To;
  reloadDocument?: boolean;
}

type To = Partial<Location> | string;
```

> `<Link>`は、ユーザーがクリックやタップによって別のページに移動できるようにするための要素です。react-router-domでは、<Link>は、リンク先のリソースを指す実際のhrefを持つアクセス可能な<a>要素をレンダリングします。`<Link reloadDocument>`を使用すると、クライアント側のルーティングをスキップして、ブラウザに通常の遷移処理をさせることができます（あたかも`<a href>`であるかのように）。

``` typescript
import * as React from "react";
import { Link } from "react-router-dom";

function UsersIndexPage({ users }) {
  return (
    <div>
      <h1>Users</h1>
      <ul>
        {users.map((user) => (
          <li key={user.id}>
            <Link to={user.id}>{user.name}</Link>
          </li>
        ))}
      </ul>
    </div>
  );
}
```
> 相対的な `<Link to>` 値 (先頭が / でないもの) は、親ルートに対して相対的に解決します。つまり、その `<Link>` を表示するルートがマッチした URL パスの上に構築されます。さらに上の階層のルートにリンクするために、`..`を含むことができます。これらの場合、`..`はコマンドラインのcd機能とまったく同じように動作します。

## Route
> RoutesとRouteは、React Routerで現在の場所に基づいて何かをレンダリングするための主要な方法です。

```typescript
declare function Routes(
  props: RoutesProps
): React.ReactElement | null;

interface RoutesProps {
  children?: React.ReactNode;
  location?: Partial<Location> | string;
}

declare function Route(
  props: RouteProps
): React.ReactElement | null;

interface RouteProps {
  caseSensitive?: boolean;
  children?: React.ReactNode;
  element?: React.ReactNode | null;
  index?: boolean;
  path?: string;
}
```

> Route は if 文のようなもので、そのパスが現在の URL にマッチすれば、その要素をレンダリングします! Route caseSensitive プロパティは、大文字と小文字を区別してマッチングするかどうかを指定します (デフォルトは false です)。locationが変わるたびに、`<Routes>`はその子`<Route>`要素をすべて調べ、最も適合するものを見つけ、そのコンポーネントをレンダリングします。`<Route>`要素は、ネストされたUIを示すためにネストされることがあり、それはまたネストされたURLパスに対応します。親ルートは、`<Outlet>`をレンダリングすることで、その子ルートをレンダリングします。

``` typescript
<Routes>
  <Route path="/" element={<Dashboard />}>
    <Route
      path="messages"
      element={<DashboardMessages />}
    />
    <Route path="tasks" element={<DashboardTasks />} />
  </Route>
  <Route path="about" element={<AboutPage />} />
</Routes>
```

## Router
``` typescript
declare function Router(
  props: RouterProps
): React.ReactElement | null;

interface RouterProps {
  basename?: string;
  children?: React.ReactNode;
  location: Partial<Location> | string;
  navigationType?: NavigationType;
  navigator: Navigator;
  static?: boolean;
}
```