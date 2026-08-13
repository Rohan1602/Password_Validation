<script setup>
import { computed, ref } from "vue";

const username = ref("");
const password = ref("");
const apiErrors = ref([]);
const successMessage = ref("");

const passwordRules = [
  {
    message: "Password must be at least 10 characters long",
    isValid: (value) => value.length >= 10,
  },
  {
    message: "Password must contain at least one lowercase letter",
    isValid: (value) => /[a-z]/.test(value),
  },
  {
    message: "Password must contain at least one uppercase letter",
    isValid: (value) => /[A-Z]/.test(value),
  },
  {
    message: "Password cannot contain spaces",
    isValid: (value) => !/\s/.test(value),
  },
];

const passwordErrors = computed(() =>
  passwordRules
    .filter((rule) => !rule.isValid(password.value))
    .map((rule) => rule.message)
);

const usernameInvalid = computed(() => username.value.trim().length === 0);

function clearApiFeedback() {
  apiErrors.value = [];
  successMessage.value = "";
}

function onUsernameInput() {
  clearApiFeedback();
}

function onPasswordInput() {
  clearApiFeedback();
}

async function submitForm() {
  clearApiFeedback();

  // Client-side validation must pass before an API request is made.
  if (usernameInvalid.value || passwordErrors.value.length > 0) {
    return;
  }

  try {
    const response = await fetch("/api/login", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        username: username.value.trim(),
        password: password.value,
      }),
    });

    if (!response.ok) {
      let fallbackMessage = "Unable to sign in. Please try again.";

      try {
        const data = await response.json();

        if (Array.isArray(data.errors) && data.errors.length > 0) {
          apiErrors.value = data.errors.map(String);
          return;
        }

        if (typeof data.message === "string" && data.message.trim()) {
          fallbackMessage = data.message;
        }
      } catch {
        // Keep the fallback message for non-JSON API responses.
      }

      apiErrors.value = [fallbackMessage];
      return;
    }

    successMessage.value = "Signed in successfully.";
  } catch {
    apiErrors.value = ["Unable to reach the server. Please try again."];
  }
}
</script>

<template>
  <main class="container">
    <section class="card" aria-labelledby="page-title">
      <h1 id="page-title">Sign in</h1>

      <form novalidate @submit.prevent="submitForm">
        <div class="field">
          <label for="username">Username</label>
          <input
            id="username"
            v-model="username"
            name="username"
            type="text"
            autocomplete="username"
            :aria-invalid="usernameInvalid"
            @input="onUsernameInput"
          />
          <p
            v-if="usernameInvalid"
            id="username-error"
            class="field-error"
          >
            Username is required
          </p>
        </div>

        <div class="field">
          <label for="password">Password</label>
          <input
            id="password"
            v-model="password"
            name="password"
            type="password"
            autocomplete="current-password"
            aria-describedby="password-errors"
            :aria-invalid="passwordErrors.length > 0"
            @input="onPasswordInput"
          />

          <ul
            v-if="passwordErrors.length > 0"
            id="password-errors"
            class="validation-errors"
            aria-live="polite"
          >
            <li v-for="error in passwordErrors" :key="error">
              {{ error }}
            </li>
          </ul>
        </div>

        <button type="submit">Sign in</button>

        <section
          v-if="apiErrors.length > 0"
          class="api-error-section"
          aria-labelledby="api-error-title"
          aria-live="polite"
        >
          <h2 id="api-error-title">Server error</h2>
          <ul>
            <li v-for="error in apiErrors" :key="error">
              {{ error }}
            </li>
          </ul>
        </section>

        <p
          v-if="successMessage"
          class="success-message"
          aria-live="polite"
        >
          {{ successMessage }}
        </p>
      </form>
    </section>
  </main>
</template>
