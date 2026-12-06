
import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  Pressable,
  SafeAreaView,
  Alert
} from 'react-native';

export default function App() {
  const [screen, setScreen] = useState('welcome');

  return (
    <SafeAreaView style={styles.container}>
      {screen === 'welcome' ? (
        <View style={styles.content}>
          <Text style={styles.heart}>❤️</Text>
          <Text style={styles.logo}>Tuko Pamoja</Text>
          <Text style={styles.tagline}>
            You are never alone.
          </Text>

          <View style={styles.welcome}>
            <Text style={styles.heading}>
              Welcome!
            </Text>
            <Text style={styles.description}>
              A caring community where older
              people can connect, make friends
              and feel supported.
            </Text>
          </View>

          <Pressable
            style={styles.primaryButton}
            onPress={() => setScreen('home')}
          >
            <Text style={styles.buttonText}>
              Explore our community
            </Text>
          </Pressable>

          <Text style={styles.footer}>
            Made with ❤️ for our community
          </Text>
        </View>
      ) : (
        <View style={styles.content}>
          <Text style={styles.logo}>Tuko Pamoja ❤️</Text>
          <Text style={styles.heading}>
            Good day!
          </Text>
          <Text style={styles.description}>
            What would you like to do today?
          </Text>

          <Pressable style={styles.feature}
            onPress={() => Alert.alert(
              'Friends',
              'Our friends community is coming soon!'
            )}>
            <Text style={styles.featureText}>
              👥  Meet new friends
            </Text>
          </Pressable>

          <Pressable style={styles.feature}
            onPress={() => Alert.alert(
              'Community',
              'Community groups are coming soon!'
            )}>
            <Text style={styles.featureText}>
              💬  Join a conversation
            </Text>
          </Pressable>

          <Pressable style={styles.feature}
            onPress={() => Alert.alert(
              'Daily check-in',
              'How are you feeling today?'
            )}>
            <Text style={styles.featureText}>
              ❤️  Daily check-in
            </Text>
          </Pressable>

          <Pressable style={styles.emergency}
            onPress={() => Alert.alert(
              'Demo only',
              'This button is not connected to emergency services yet. Please use your trusted contact or local emergency services if you need immediate help.'
            )}>
            <Text style={styles.buttonText}>
              🆘 I NEED HELP
            </Text>
          </Pressable>

          <Pressable onPress={() => setScreen('welcome')}>
            <Text style={styles.back}>Back to welcome</Text>
          </Pressable>
        </View>
      )}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#FFF9F3',
  },
  content: {
    flex: 1,
    justifyContent: 'center',
    padding: 25,
  },
  heart: {
    fontSize: 48,
    textAlign: 'center',
  },
  logo: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#246B55',
    textAlign: 'center',
    marginTop: 10,
  },
  tagline: {
    fontSize: 18,
    color: '#777',
    textAlign: 'center',
    marginBottom: 35,
  },
  welcome: {
    backgroundColor: '#E8F3EA',
    padding: 25,
    borderRadius: 18,
    marginBottom: 25,
  },
  heading: {
    fontSize: 27,
    fontWeight: 'bold',
    color: '#245B47',
    marginBottom: 12,
  },
  description: {
    fontSize: 18,
    lineHeight: 28,
    color: '#555',
    marginBottom: 25,
  },
  primaryButton: {
    backgroundColor: '#246B55',
    padding: 19,
    borderRadius: 14,
    alignItems: 'center',
  },
  buttonText: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: 'bold',
    textAlign: 'center',
  },
  footer: {
    textAlign: 'center',
    color: '#888',
    marginTop: 35,
  },
  feature: {
    backgroundColor: '#E8F3EA',
    padding: 20,
    borderRadius: 14,
    marginBottom: 14,
  },
  featureText: {
    fontSize: 18,
    color: '#245B47',
    fontWeight: 'bold',
  },
  emergency: {
    backgroundColor: '#B83232',
    padding: 22,
    borderRadius: 14,
    marginTop: 15,
  },
  back: {
    textAlign: 'center',
    color: '#246B55',
    fontSize: 16,
    marginTop: 25,
  },
});

