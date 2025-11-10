```
<script setup>
import { ref } from 'vue'

const msg = ref('Hello World!')
</script>

<template>
  <div class="tabs">
    <!-- Hidden radio buttons -->
    <input type="radio" name="tab" id="tab-intro" checked>
    <input type="radio" name="tab" id="tab-details">

    <!-- Tab Headers -->
    <div class="tab-headers">
      <label for="tab-intro" class="tab-label">Intro</label>
      <label for="tab-details" class="tab-label">Details</label>
      <span class="tab-underline"></span>
    </div>

    <!-- Tab Contents -->
    <div class="tab-content">
      <div class="content intro">
        <h3>Introduction Section</h3>
        <p>This is the introduction tab content for mobile screens.</p>
      </div>

      <div class="content details">
        <div class="affiliate-banner">
          <img src="your-image.png" alt="Affiliate Image" />
          <div class="features">
            <div class="feature">
              <span>⚠️</span> Complete variety of products
            </div>
            <div class="feature">
              <span>🏆</span> Simple & flat commission structure
            </div>
            <div class="feature">
              <span>💰</span> Trusted and secure
            </div>
            <div class="feature">
              <span>🤝</span> No setup fees
            </div>
          </div>
          <button class="cta">Become An Affiliate</button>
        </div>
      </div>
    </div>
  </div>
</template>



<style scoped>
.tabs {
  width: 100%;
  color: #fff;
  background-color: #0f1117;
  padding: 1rem;
  position: relative;
}

/* Hide the radio inputs */
.tabs input {
  display: none;
}

/* Tab headers container */
.tab-headers {
  display: flex;
  gap: 24px;
  position: relative;
  
  padding-bottom: 0.5rem;
}

/* Tab label */
.tab-label {
  position: relative;
  font-weight: 500;
  color: #ccc;
  cursor: pointer;
  padding: 8px 0;
  transition: color 0.3s ease;
}

.tab-label:hover {
  color: #fff;
}

/* Underline indicator */
.tab-underline {
  position: absolute;
  bottom: -2px;
  height: 3px;
  background-color: #ffcc00;
  border-radius: 2px;
  width: 50px;
  left: 0;
  transition: all 0.3s ease;
}

/* Move underline based on checked tab */
#tab-details:checked ~ .tab-headers .tab-underline {
  left: 68px; /* adjust this value based on label width and spacing */
}

/* Active tab text color */
#tab-intro:checked ~ .tab-headers label[for="tab-intro"],
#tab-details:checked ~ .tab-headers label[for="tab-details"] {
  color: #fff;
}

/* Content wrapper */
.tab-content {
  position: relative;
  margin-top: 1.5rem;
}

/* Base content style */
.content {
  opacity: 0;
  visibility: hidden;
  position: absolute;
  top: 0;
  width: 100%;
  transition: opacity 0.4s ease, visibility 0.4s ease;
}

/* Show content with fade-in */
#tab-intro:checked ~ .tab-content .intro,
#tab-details:checked ~ .tab-content .details {
  opacity: 1;
  visibility: visible;
  position: relative;
}

/* Desktop view: only show details, hide tabs */
@media (min-width: 769px) {
  .tab-headers {
    display: none;
  }
  .content.intro {
    display: none;
  }
  .content.details {
    opacity: 1;
    visibility: visible;
    position: relative;
  }
}

/* Example styles for the details content */
.affiliate-banner {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.affiliate-banner img {
  max-width: 280px;
  border-radius: 12px;
  margin-bottom: 1rem;
}

.features {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  margin-bottom: 1.5rem;
}

.feature {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.9rem;
}

.cta {
  background-color: #20b2aa;
  color: #fff;
  border: none;
  padding: 10px 24px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.cta:hover {
  background-color: #1e9e97;
}
</style>
```
