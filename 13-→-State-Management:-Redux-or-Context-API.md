## Overview
Managing state in React Native applications is crucial for handling data across components. This section introduces global state management using two popular approaches: Redux and Context API.

### State Management Approaches

- **Context API**: A built-in React feature for managing global state without additional libraries.
- **Redux**: A predictable state container that provides a centralized store for managing application state.

### Context API

- **Provider & Consumer**: Using the `Provider` to pass data and the `Consumer` to consume it in components.
- **useContext Hook**: Accessing context values directly within functional components.

### Redux

- **Store**: Centralized store holding the application state.
- **Actions & Reducers**: Actions trigger state changes handled by reducers.
- **Connect**: Connecting React components to the Redux store using `connect` or hooks (`useSelector`, `useDispatch`).