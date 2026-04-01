import React from 'react';
import {
  SafeAreaView,
  ScrollView,
  View,
  Text,
  StyleSheet,
  StatusBar,
} from 'react-native';

export default function App() {
  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="dark-content" />

      {/* Scroll vertical principal */}
      <ScrollView contentContainerStyle={styles.scrollContent}>
        {/* Cabeçalho */}
        <Text style={styles.title}>Sobre o App</Text>

        {/* Texto longo */}
        <Text style={styles.paragraph}>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod
          tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
          veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
          commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
          velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint
          occaecat cupidatat non proident, sunt in culpa qui officia deserunt
          mollit anim id est laborum. Lorem ipsum dolor sit amet, consectetur
          adipiscing elit. Integer nec odio. Praesent libero. Sed cursus ante
          dapibus diam. Sed nisi. Nulla quis sem at nibh elementum imperdiet.
          Duis sagittis ipsum. Praesent mauris. Fusce nec tellus sed augue semper
          porta. Mauris massa. Vestibulum lacinia arcu eget nulla. Class aptent
          taciti sociosqu ad litora torquent per conubia nostra, per inceptos
          himenaeos. Curabitur sodales ligula in libero. Sed dignissim lacinia
          nunc. Curabitur tortor. Pellentesque nibh. Aenean quam. In scelerisque
          sem at dolor. Maecenas mattis. Sed convallis tristique sem. Proin ut
          ligula vel nunc egestas porttitor. Morbi lectus risus, iaculis vel,
          suscipit quis, luctus non, massa. Fusce ac turpis quis ligula lacinia
          aliquet. Mauris ipsum. Nulla metus metus, ullamcorper vel, tincidunt
          sed, euismod in, nibh. Quisque volutpat condimentum velit. Class aptent
          taciti sociosqu ad litora torquent per conubia nostra, per inceptos
          himenaeos. Nam nec ante. Sed lacinia, urna non tincidunt mattis, tortor
          neque adipiscing diam, a cursus ipsum ante quis turpis. Nulla facilisi.
          Ut fringilla. Suspendisse potenti.
        </Text>

        {/* Cards informativos */}
        <View style={styles.card}>
          <Text style={styles.cardTitle}>Versão</Text>
          <Text style={styles.cardText}>1.0.0</Text>
        </View>

        <View style={styles.card}>
          <Text style={styles.cardTitle}>Plataforma</Text>
          <Text style={styles.cardText}>React Native + Expo</Text>
        </View>

        <View style={styles.card}>
          <Text style={styles.cardTitle}>Status</Text>
          <Text style={styles.cardText}>Ativo</Text>
        </View>

        {/* Categorias */}
        <Text style={styles.sectionTitle}>Categorias</Text>

        {/* Scroll horizontal */}
        <ScrollView
          horizontal
          showsHorizontalScrollIndicator={false}
          contentContainerStyle={styles.chipsContainer}
        >
          <View style={styles.chip}>
            <Text style={styles.chipText}>Tecnologia</Text>
          </View>

          <View style={styles.chip}>
            <Text style={styles.chipText}>Educação</Text>
          </View>

          <View style={styles.chip}>
            <Text style={styles.chipText}>Mobile</Text>
          </View>

          <View style={styles.chip}>
            <Text style={styles.chipText}>UI/UX</Text>
          </View>

          <View style={styles.chip}>
            <Text style={styles.chipText}>Produtividade</Text>
          </View>
        </ScrollView>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f2f4f7',
  },
  scrollContent: {
    padding: 20,
    paddingBottom: 40,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 16,
    color: '#111827',
  },
  paragraph: {
    fontSize: 16,
    lineHeight: 26,
    color: '#374151',
    marginBottom: 24,
    textAlign: 'justify',
  },
  card: {
    backgroundColor: '#ffffff',
    borderRadius: 16,
    padding: 18,
    marginBottom: 16,
    shadowColor: '#000',
    shadowOpacity: 0.08,
    shadowRadius: 6,
    shadowOffset: { width: 0, height: 3 },
    elevation: 3,
  },
  cardTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#1f2937',
    marginBottom: 6,
  },
  cardText: {
    fontSize: 15,
    color: '#4b5563',
  },
  sectionTitle: {
    fontSize: 22,
    fontWeight: 'bold',
    marginTop: 10,
    marginBottom: 14,
    color: '#111827',
  },
  chipsContainer: {
    paddingRight: 10,
  },
  chip: {
    backgroundColor: '#2563eb',
    paddingVertical: 10,
    paddingHorizontal: 18,
    borderRadius: 999,
    marginRight: 12,
  },
  chipText: {
    color: '#ffffff',
    fontSize: 14,
    fontWeight: '600',
  },
});
