## Overview
Optimizing app performance is crucial for delivering a smooth and responsive user experience in React Native applications. This section covers various techniques and strategies for improving app performance and addressing potential bottlenecks.

### Performance Optimization Techniques

1. **Code Splitting**: Splitting code bundles to load only required modules on demand, reducing initial load times.
2. **Component Memoization**: Memoizing components to prevent unnecessary re-renders and optimize rendering performance.
3. **Image Optimization**: Compressing and optimizing images to reduce app size and improve loading times.
4. **Performance Profiling**: Identifying performance bottlenecks using profiling tools to optimize critical areas.
5. **Reducing UI Rendering**: Minimizing complex UI rendering and using FlatList for efficient list rendering.

### Performance Monitoring

- **Profiling Tools**: Leveraging React DevTools, Flipper, or other profiling tools to identify performance issues.
- **Monitoring Metrics**: Tracking metrics like CPU usage, memory allocation, and network requests for optimization.

### Example (Code Splitting with @react-native-firebase/analytics)

```javascript
import analytics from '@react-native-firebase/analytics';

function trackEvent (){
  analytics().logEvent('Button_Clicked');
};
