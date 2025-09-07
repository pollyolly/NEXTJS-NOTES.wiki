## Performance 

Lazy Load
- lazy load image and component
```javascript
const LazyComponent = React.lazy(() => import('./BigComponent'));
```
Optimize Loading Image
- Reduce Image size (Reduce Image file size) and Image resolution (Reduce Content Drawing)
- Serve in Webp format
```
```
Memoization
```javascript
const ExpensiveComponent = React.memo(({ data }) => {
  return <div>{data}</div>;
});
```
Code Splitting
- Download only the necessary Page not the whole source code
- Paired with Suspense to make sure not blank page
```javscript
const Page = React.lazy(() => import('./Page'));
```
```
<Suspense fallback={<LoadingSpinner />}>
  <Page />
</Suspense>
```
CDN Files
- Host static files
```
```
Optimize API Call
- Debounce and Caching
```javascript
const debounce = (func, delay) => {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => func(...args), delay);
  };
};
```
Enable Server Side
- Improve SEO
- Page load fast
```
```
Websocket
- Use websocket for realtime update
```
```
Minified and Compressed everything
- Enable Gzip
```
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css application/javascript
</IfModule>
```
