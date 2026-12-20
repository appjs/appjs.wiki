import { useEffect, useState } from 'react';
import { StatusBar } from 'expo-status-bar';
import {
  Alert,
  SafeAreaView,
  ScrollView,
  StyleSheet,
  Text,
  View,
  Pressable,
} from 'react-native';

export default function App() {
  const [cash, setCash] = useState(500);
  const [level, setLevel] = useState(1);
  const [tipsCollected, setTipsCollected] = useState(0);
  const [goldThemeUnlocked, setGoldThemeUnlocked] = useState(false);

  const incomePerSecond = level * 5;
  const upgradeCost = Math.floor(100 * Math.pow(level, 1.5));
  const accent = goldThemeUnlocked ? '#FFD166' : '#38D9A9';

  useEffect(() => {
    const timer = setInterval(() => {
      setCash((currentCash) => currentCash + incomePerSecond);
    }, 1000);
    return () => clearInterval(timer);
  }, [incomePerSecond]);

  function formatCash(amount) {
    if (amount >= 1_000_000) return `$${(amount / 1_000_000).toFixed(2)}M`;
    if (amount >= 1_000) return `$${(amount / 1_000).toFixed(1)}K`;
    return `$${Math.floor(amount)}`;
  }

  function upgradeBusiness() {
    if (cash < upgradeCost) return;
    setCash((currentCash) => currentCash - upgradeCost);
    setLevel((currentLevel) => currentLevel + 1);
  }

  function collectTips() {
    setCash((currentCash) => currentCash + 25);
    setTipsCollected((count) => count + 1);
  }

  function unlockTheme() {
    if (goldThemeUnlocked || cash < 2500) return;
    setCash((currentCash) => currentCash - 2500);
    setGoldThemeUnlocked(true);
  }

  return (
    <SafeAreaView style={styles.safeArea}>
      <StatusBar style="light" />
      <ScrollView contentContainerStyle={styles.container}>
        <View style={styles.header}>
          <Text style={styles.brand}>POCKET CITY</Text>
          <Pressable
            accessibilityRole="button"
            accessibilityLabel="About monetization"
            hitSlop={12}
            onPress={() =>
              Alert.alert(
                'A fair free-to-play game',
                'This starter has no real ads or purchases connected. Before release, connect a rewarded-ad provider and the app stores’ in-app purchase system, disclose data use, and keep purchases optional.',
              )
            }
            style={styles.infoButton}
          >
            <Text style={styles.infoText}>i</Text>
          </Pressable>
        </View>

        <View style={[styles.treasury, { borderColor: `${accent}55` }]}>
          <Text style={styles.eyebrow}>CITY TREASURY</Text>
          <Text style={styles.cash}>{formatCash(cash)}</Text>
          <View style={styles.incomeRow}>
            <Text style={[styles.income, { color: accent }]}>
              ⚡ {formatCash(incomePerSecond)} / sec
            </Text>
            <Text style={styles.earning}>Earning live</Text>
          </View>
        </View>

        <View style={styles.businessCard}>
          <View style={[styles.storeIcon, { backgroundColor: `${accent}25` }]}>
            <Text style={styles.storeEmoji}>☕</Text>
          </View>
          <View style={styles.businessDetails}>
            <Text style={styles.businessName}>Corner Coffee</Text>
            <Text style={styles.muted}>
              Level {level} · {formatCash(incomePerSecond)} / sec
            </Text>
          </View>
          <Text style={[styles.chevron, { color: accent }]}>›</Text>
        </View>

        <ActionButton
          disabled={cash < upgradeCost}
          label={`Upgrade business · ${formatCash(upgradeCost)}`}
          onPress={upgradeBusiness}
          primary
          accent={accent}
        />
        <ActionButton
          label={`Collect customer tips · +$25 (${tipsCollected})`}
          onPress={collectTips}
        />

        <Text style={styles.sectionTitle}>CITY UPGRADES</Text>
        <View style={styles.themeCard}>
          <View style={styles.themeCopy}>
            <Text style={styles.businessName}>Golden hour theme</Text>
            <Text style={styles.muted}>
              {goldThemeUnlocked ? 'Unlocked' : 'A new look for your city'}
            </Text>
          </View>
          {goldThemeUnlocked ? (
            <Text style={styles.unlocked}>✓</Text>
          ) : (
            <Pressable
              accessibilityRole="button"
              disabled={cash < 2500}
              onPress={unlockTheme}
              style={({ pressed }) => [
                styles.themeButton,
                { backgroundColor: accent },
                cash < 2500 && styles.disabled,
                pressed && cash >= 2500 && styles.pressed,
              ]}
            >
              <Text style={styles.themeButtonText}>$2.5K</Text>
            </Pressable>
          )}
        </View>

        <Text style={styles.disclaimer}>
          Prototype build · No ads, tracking, or real-money purchases are active.
        </Text>
      </ScrollView>
    </SafeAreaView>
  );
}

function ActionButton({ label, onPress, disabled, primary, accent }) {
  return (
    <Pressable
      accessibilityRole="button"
      disabled={disabled}
      onPress={onPress}
      style={({ pressed }) => [
        styles.actionButton,
        primary ? { backgroundColor: accent } : styles.secondaryButton,
        disabled && styles.disabled,
        pressed && !disabled && styles.pressed,
      ]}
    >
      <Text style={[styles.actionText, !primary && styles.secondaryText]}>
        {label}
      </Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  safeArea: {
    flex: 1,
    backgroundColor: '#101820',
  },
  container: {
    paddingHorizontal: 20,
    paddingTop: 16,
    paddingBottom: 32,
  },
  header: {
    height: 44,
    marginBottom: 12,
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
  },
  brand: {
    color: '#F3F7F5',
    fontSize: 16,
    fontWeight: '800',
    letterSpacing: 2,
  },
  infoButton: {
    position: 'absolute',
    right: 4,
    width: 30,
    height: 30,
    borderRadius: 15,
    borderWidth: 1,
    borderColor: '#56636A',
    alignItems: 'center',
    justifyContent: 'center',
  },
  infoText: { color: '#CBD3D6', fontSize: 16, fontWeight: '700' },
  treasury: {
    padding: 22,
    marginBottom: 20,
    borderRadius: 24,
    borderWidth: 1,
    backgroundColor: '#1C2B35',
  },
  eyebrow: {
    color: '#D5DDDF',
    fontSize: 12,
    letterSpacing: 1.5,
  },
  cash: {
    color: '#F3F7F5',
    fontSize: 42,
    fontWeight: '800',
    marginTop: 8,
  },
  incomeRow: {
    marginTop: 12,
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  income: { fontSize: 14, fontWeight: '700' },
  earning: { color: '#C4CCCE', fontSize: 12 },
  businessCard: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 16,
    borderRadius: 20,
    backgroundColor: '#1B2730',
    marginBottom: 14,
  },
  storeIcon: {
    width: 56,
    height: 56,
    borderRadius: 16,
    alignItems: 'center',
    justifyContent: 'center',
  },
  storeEmoji: { fontSize: 28 },
  businessDetails: { flex: 1, marginLeft: 14 },
  businessName: { color: '#F3F7F5', fontSize: 16, fontWeight: '700' },
  muted: { color: '#B5C0C4', fontSize: 13, marginTop: 4 },
  chevron: { fontSize: 28, paddingHorizontal: 4 },
  actionButton: {
    minHeight: 52,
    borderRadius: 15,
    alignItems: 'center',
    justifyContent: 'center',
    paddingHorizontal: 12,
    marginBottom: 12,
  },
  secondaryButton: {
    borderWidth: 1,
    borderColor: '#607078',
    backgroundColor: 'transparent',
  },
  actionText: {
    color: '#10221D',
    fontSize: 14,
    fontWeight: '800',
    textAlign: 'center',
  },
  secondaryText: { color: '#F3F7F5' },
  disabled: { opacity: 0.4 },
  pressed: { opacity: 0.75 },
  sectionTitle: {
    color: '#D5DDDF',
    fontSize: 13,
    fontWeight: '800',
    letterSpacing: 1.4,
    marginTop: 14,
    marginBottom: 10,
  },
  themeCard: {
    minHeight: 76,
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#1B2730',
    borderRadius: 16,
    padding: 14,
  },
  themeCopy: { flex: 1 },
  themeButton: {
    minWidth: 68,
    paddingHorizontal: 12,
    paddingVertical: 10,
    borderRadius: 12,
    alignItems: 'center',
  },
  themeButtonText: { color: '#10221D', fontWeight: '800' },
  unlocked: { color: '#38D9A9', fontSize: 22, fontWeight: '800' },
  disclaimer: {
    marginTop: 22,
    color: '#89969B',
    fontSize: 12,
    lineHeight: 18,
    textAlign: 'center',
  },
});
