<template>
  <div class="register-page">
    <h1>User Registration</h1>

    <form @submit.prevent="registerUser" class="register-form">
      <div class="form-group">
        <label>Full Name:</label>
        <input v-model="form.name" type="text" placeholder="Enter your full name" required />
      </div>

      <div class="form-group">
        <label>Email:</label>
        <input v-model="form.email" type="email" placeholder="Enter your email" required />
      </div>

      <div class="form-group">
        <label>Password:</label>
        <input v-model="form.password" type="password" placeholder="Enter your password" required />
      </div>

      <button type="submit">Register</button>
    </form>

    <div v-if="message" class="success-msg">
      {{ message }}
    </div>
  </div>
</template>

<script>
export default {
  name: "UserRegister",
  data() {
    return {
      form: {
        name: "",
        email: "",
        password: ""
      },
      message: ""
    };
  },
  methods: {
    registerUser() {
      // Here you can connect with backend API later
      console.log("User Data:", this.form);
      this.message = `User ${this.form.name} registered successfully!`;
      this.form = { name: "", email: "", password: "" };
    }
  }
};
</script>

<style scoped>
.register-page {
  max-width: 400px;
  margin: 80px auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}
.register-page h1 {
  text-align: center;
  margin-bottom: 20px;
}
.form-group {
  margin-bottom: 15px;
}
input {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
button {
  width: 100%;
  background-color: #42b983;
  color: white;
  padding: 10px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
button:hover {
  background-color: #2a9d73;
}
.success-msg {
  margin-top: 15px;
  color: green;
  text-align: center;
}
</style>
