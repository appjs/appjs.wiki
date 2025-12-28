import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';
import { LinearGradient } from 'expo-linear-gradient';

export default function App() {
  return (
    <LinearGradient
      colors={['#7EC8FF', '#4A90E2']}
      style={styles.container}
    >
      <Text style={styles.title}>Brainy 🧠</Text>

      <TouchableOpacity style={[styles.button, styles.blue]}>
        <Text style={styles.buttonText}>📘 وحدك</Text>
      </TouchableOpacity>

      <TouchableOpacity style={[styles.button, styles.green]}>
        <Text style={styles.buttonText}>👫 مع أصحابك</Text>
      </TouchableOpacity>

      <TouchableOpacity style={[styles.button, styles.orange]}>
        <Text style={styles.buttonText}>🌍 مع ناس جداد</Text>
      </TouchableOpacity>

      <TouchableOpacity style={[styles.button, styles.yellow]}>
        <Text style={styles.buttonText}>🚀 ابدأ التحدي!</Text>
      </TouchableOpacity>
    </LinearGradient>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  title: {
    fontSize: 42,
    fontWeight: 'bold',
    color: '#fff',
    marginBottom: 40,
  },
  button: {
    width: '100%',
    paddingVertical: 18,
    borderRadius: 25,
    marginVertical: 10,
    alignItems: 'center',
  },
  blue: { backgroundColor: '#3B82F6' },
  green: { backgroundColor: '#22C55E' },
  orange: { backgroundColor: '#F97316' },
  yellow: { backgroundColor: '#FACC15' },
  buttonText: {
    color: '#fff',
    fontSize: 20,
    fontWeight: 'bold',
  },
});