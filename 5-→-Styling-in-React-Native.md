# 5 → Styling in React Native

## Overview
Styling plays a vital role in designing visually appealing React Native applications. This guide offers instructions and best practices for styling components using both inline styles and the `StyleSheet` API.

## Inline Styles

1. **Applying Inline Styles**
   - Inline styles allow applying styles directly to components using JavaScript objects.
   - Example:

    ```javascript
    const App = () => {
      return (
        <View style={{ backgroundColor: 'lightblue', padding: 20 }}>
          <Text style={{ fontSize: 18, color: 'black' }}>Styled Text</Text>
        </View>
      );
    };
    ```

2. **Pros and Cons**
   - Discuss the benefits and limitations of using inline styles in React Native.

## `StyleSheet` API

1. **Using the `StyleSheet` API**
   - `StyleSheet` provides a more organized way to define and manage styles in React Native.
   - Example:

    ```javascript
    import { StyleSheet } from 'react-native';

    const styles = StyleSheet.create({
      container: {
        backgroundColor: 'lightblue',
        padding: 20,
      },
      text: {
        fontSize: 18,
        color: 'black',
      },
    });

    const App = () => {
      return (
        <View style={styles.container}>
          <Text style={styles.text}>Styled Text</Text>
        </View>
      );
    };
    ```

2. **Advantages**
   - Discuss the advantages of using the `StyleSheet` API for styling.

## Best Practices

1. **Consistency and Reusability**
   - Best practices for maintaining consistency and reusability of styles across components.

2. **Performance Considerations**
   - Tips for optimizing performance when styling components in React Native.

## Additional Resources
- [React Native Styling](https://reactnative.dev/docs/style)
- [StyleSheet API Reference](https://reactnative.dev/docs/stylesheet)

## Conclusion
Styling components is a crucial aspect of creating visually appealing React Native apps. This guide introduces styling methodologies using inline styles and the `StyleSheet` API, providing a foundation for effective UI design in your projects.
