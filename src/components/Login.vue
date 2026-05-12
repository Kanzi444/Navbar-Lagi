<template>
  <div class="login-container">
    

    <form @submit.prevent="handleLogin">
    <h2>Login register ke sekolah </h2><h3>SMK <strong>YADIKA</strong> SOREANG</h3>
      <div class="form-group">
        <label>Email</label><br>
        <input type="email" v-model="email" placeholder="gmail" required />
      </div>

      <div class="form-group">
        <label>Password</label><br>
        <input type="password" v-model="password" placeholder="password" required />
      </div>

      <button type="submit">REGISTER</button>
    </form>
  </div>
</template>

<script>

export default {
  name: "Login",
  data() {
    return {
      email: "",
      password: ""
    }
  },
  methods: {
    handleLogin() {
      console.log("Email:", this.email)
      console.log("Password:", this.password)
    }
  }
}
</script>

<style>
.login-container {
  max-width: 400px;
  margin: 40px auto;
  padding: 20px;
  background: #ffffff;
  border-radius: 10px;
  display:flex;
  justify-content:center;
  box-shadow:10px;
  backdrop-filter:blur(10px);
  background-size: 130%;
  background-position:center;
  background-repeat: no-repeat;
  background-image:url('https://images.pexels.com/photos/1341279/pexels-photo-1341279.jpeg?cs=srgb&dl=pexels-kaip-1341279.jpg&fm=jpg');
}
label{
    color:white;
    font-family:bold;
    font-size:20px;
    justify-content:center;
    display:flex;
}
.form-group {
  margin-bottom: 15px;
  display:block;
  justify-content:center;
}
.form-group ,input{
  width:100%;
}
button {
  width: 100%;
  padding: 10px;
}
</style>