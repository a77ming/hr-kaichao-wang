<template>
  <div class="min-h-screen">
    <!-- Navigation -->
    <Navigation />
    
    <!-- Hero Section -->
    <HeroSection />
    
    <!-- Features Section -->
    <FeaturesSection />
    
    <!-- Workflow Section -->
    <WorkflowSection />
    
    <!-- Comparison Section -->
    <ComparisonSection />
    
    <!-- Testimonials Section -->
    <TestimonialsSection />
    
    <!-- Technical Advantages -->
    <TechnicalSection />
    
    <!-- Supported Platforms -->
    <PlatformsSection />
    
    <!-- Download Section -->
    <DownloadSection />
    
    <!-- FAQ Section -->
    <FAQSection />
    
    <!-- Footer -->
    <FooterSection />
  </div>
</template>

<script>
import Navigation from './components/Navigation.vue'
import HeroSection from './components/HeroSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import WorkflowSection from './components/WorkflowSection.vue'
import ComparisonSection from './components/ComparisonSection.vue'
import TestimonialsSection from './components/TestimonialsSection.vue'
import TechnicalSection from './components/TechnicalSection.vue'
import PlatformsSection from './components/PlatformsSection.vue'
import DownloadSection from './components/DownloadSection.vue'
import FAQSection from './components/FAQSection.vue'
import FooterSection from './components/FooterSection.vue'

export default {
  name: 'App',
  components: {
    Navigation,
    HeroSection,
    FeaturesSection,
    WorkflowSection,
    ComparisonSection,
    TestimonialsSection,
    TechnicalSection,
    PlatformsSection,
    DownloadSection,
    FAQSection,
    FooterSection
  }
}
</script>