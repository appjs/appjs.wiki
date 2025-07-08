# import React, { useState } from "react";
import { StyleSheet, View, Text, TouchableOpacity, Picker, Button } from "react-native";
import * as Speech from "expo-speech";

// צבעים לדוגמה עם תרגומים
const COLORS = [
  {
    hex: "#FF0000",
    key: "red",
    names: {
      en: "Red",
      he: "אדום",
      es: "Rojo",
      ar: "أحمر",
      fr: "Rouge",
    },
  },
  {
    hex: "#00FF00",
    key: "green",
    names: {
      en: "Green",
      he: "ירוק",
      es: "Verde",
      ar: "أخضر",
      fr: "Vert",
    },
  },
  {
    hex: "#0000FF",
    key: "blue",
    names: {
      en: "Blue",
      he: "כחול",
      es: "Azul",
      ar: "أزرق",
      fr: "Bleu",
    },
  }
];

// קודי שפה ל־Text-to-Speech
const LANG_CODES = {
  en: "en-US",
  he: "he-IL",
  es: "es-ES",
  ar: "ar-SA",
  fr: "fr-FR",
};

const LANGUAGES = [
  { code: "en", label: "English" },
  { code: "he", label: "עברית" },
  { code: "es", label: "Español" },
  { code: "ar", label: "العربية" },
  { code: "fr", label: "Français" },
];

export default function App() {
  // שפת ממשק
  const [language, setLanguage] = useState("en");
  // צבע נבחר (מדגים שליפה)
  const [selectedColor, setSelectedColor] = useState(COLORS[0]);

  const speak = () => {
    const text = selectedColor.names[language];
    const langCode = LANG_CODES[language];
    Speech.speak(text, { language: langCode });
  };

  return (
    <View style={styles.container}>
      {/* כותרת ואפשרות לשפה */}
      <View style={styles.languageRow}>
        <Text style={styles.title}>Color Identifier</Text>
        <Picker
          selectedValue={language}
          style={styles.picker}
          onValueChange={setLanguage}
          mode="dropdown"
        >
          {LANGUAGES.map((lang) => (
            <Picker.Item key={lang.code} label={lang.label} value={lang.code} />
          ))}
        </Picker>
      </View>
      {/* צבעים לדוגמה */}
      <View style={styles.colorsRow}>
        {COLORS.map((color) => (
          <TouchableOpacity
            key={color.hex}
            style={[
              styles.colorCircle,
              { backgroundColor: color.hex },
              selectedColor.hex === color.hex && styles.selected,
            ]}
            onPress={() => setSelectedColor(color)}
          />
        ))}
      </View>
      {/* שם הצבע */}
      <Text style={styles.colorName}>{selectedColor.names[language]}</Text>
      {/* כפתור השמעה */}
      <Button title="Say Color" onPress={speak} color="#333" />
      <Text style={styles.instructions}>
        Choose a color and language. Soon: take a photo and get the color!
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: "center", alignItems: "center", backgroundColor: "#fff" },
  title: { fontSize: 26, fontWeight: "bold", marginBottom: 20 },
  languageRow: {
    flexDirection: "row",
    alignItems: "center",
    marginBottom: 30,
    gap: 20,
  },
  picker: { height: 40, width: 140 },
  colorsRow: { flexDirection: "row", marginBottom: 40 },
  colorCircle: {
    width: 60, height: 60, borderRadius: 30, margin: 10, borderWidth: 2, borderColor: "#eee",
  },
  selected: { borderColor: "#333", borderWidth: 3 },
  colorName: { fontSize: 32, fontWeight: "600", marginBottom: 20 },
  instructions: { fontSize: 15, color: "#888", marginTop: 40, textAlign: "center", paddingHorizontal: 16 },
});
npx expo install expo-speech