## Overview
Navigation is a critical aspect of React Native applications, enabling seamless movement between different screens or sections within an app. This section introduces React Navigation, a popular navigation library, and provides guidance on creating navigators.

### React Navigation

- **Navigator Setup**: Setting up different types of navigators, such as Stack Navigator, Tab Navigator, Drawer Navigator, etc.
- **Screen Navigation**: Defining screens and navigating between them using navigation actions.
- **Passing Parameters**: Passing parameters between screens during navigation.

### Example Snippet

```javascript
// Example of Stack Navigator setup
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import HomeScreen from './HomeScreen';
import DetailsScreen from './DetailsScreen';

const Stack = createStackNavigator();

const AppNavigator = () => {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Details" component={DetailsScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
};

export default AppNavigator;
```

## HomeScreen.js
```javascript
import React from 'react';
import { View, Text, Button } from 'react-native';

const HomeScreen = ({ navigation }) => {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Home Screen</Text>
      <Button
        title="Go to Details"
        onPress={() => navigation.navigate('Details', { itemId: 123 })}
      />
    </View>
  );
};

export default HomeScreen;
```

## HomeScreen.js
```javascript
import React from 'react';
import { View, Text, Button } from 'react-native';

const HomeScreen = ({ navigation }) => {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Home Screen</Text>
      <Button
        title="Go to Details"
        onPress={() => navigation.navigate('Details', { itemId: 123 })}
      />
    </View>
  );
};

export default HomeScreen;