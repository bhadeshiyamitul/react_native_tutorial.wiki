# 4 → Components and JSX

## Overview
Components and JSX are fundamental aspects of React Native app development. This guide provides an explanation of React Native components and the JSX syntax used for creating user interfaces.

## React Native Components

1. **Functional Components**
   - Functional components are defined using JavaScript functions.
   - Example:

    ```javascript
    const FunctionalComponent = () => {
      return (
        <View>
          <Text>This is a functional component.</Text>
        </View>
      );
    };
    ```

2. **Class Components**
   - Class components utilize ES6 classes and can manage state and lifecycle methods.
   - Example:

    ```javascript
    class ClassComponent extends React.Component {
      constructor(props) {
        super(props);
        this.state = {
          count: 0
        };
      }

      render() {
        return (
          <View>
            <Text>Count: {this.state.count}</Text>
          </View>
        );
      }
    }
    ```

## JSX (JavaScript XML)

1. **Understanding JSX Syntax**
   - JSX is a syntax extension for JavaScript used in React Native.
   - Example:

    ```javascript
    const element = <View><Text>Hello, React Native!</Text></View>;
    ```

2. **Using JSX in React Native**
   - JSX is used to define UI elements and apply styles.
   - Example:

    ```javascript
    const App = () => {
      return (
        <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
          <Text>Welcome to my React Native app!</Text>
        </View>
      );
    };
    ```

## Additional Concepts

1. **Props and State**
   - Props are used for passing data between components.
   - State is used for managing internal component data.
   - Examples illustrating props and state usage.

2. **Styling Components**
   - React Native components can be styled using inline styles and the `StyleSheet` API.
   - Examples demonstrating styling techniques.

## Best Practices
- Guidelines and best practices for organizing components and using JSX in React Native.

## Additional Resources
- [React Native Components and APIs](https://reactnative.dev/docs/components-and-apis)
- [JSX in Depth](https://reactjs.org/docs/jsx-in-depth.html)

## Conclusion
Understanding React Native components and JSX syntax is essential for building intuitive user interfaces. This guide introduces these concepts and provides resources for further exploration, aiding in the creation of interactive and visually appealing React Native apps.
