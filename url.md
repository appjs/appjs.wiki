import React from 'react';
import { View, Text, FlatList, TouchableOpacity, Linking, StyleSheet } from 'react-native';

const shops = [
  { id: '1', name: 'Goyal Kirana', address: 'Balod, Durg', phone: '+919876543210' },
  { id: '2', name: 'Sharma General Store', address: 'Durg City', phone: '+919812345678' },
];

export default function App() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>🏪 Meri Dukan</Text>
      <FlatList
        data={shops}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <View style={styles.card}>
            <Text style={styles.shopName}>{item.name}</Text>
            <Text>{item.address}</Text>
            <TouchableOpacity onPress={() => Linking.openURL(`tel:${item.phone}`)}>
              <Text style={styles.callBtn}>📞 Call</Text>
            </TouchableOpacity>
          </View>
        )}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 20, backgroundColor: '#f7f7f7' },
  title: { fontSize: 24, fontWeight: 'bold', marginBottom: 20 },
  card: { backgroundColor: '#fff', padding: 15, borderRadius: 10, marginBottom: 15, elevation: 2 },
  shopName: { fontSize: 18, fontWeight: '600' },
  callBtn: { marginTop: 5, color: 'green', fontWeight: 'bold' },
});