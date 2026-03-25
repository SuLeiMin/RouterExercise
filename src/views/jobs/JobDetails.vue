<template>
  <div>
    <h1>Job Details</h1>
    <p>Job ID: {{ id }}</p>
  </div>
</template>

<script>
export default {
  name: "JobDetailsView",
  data() {
    return {
      id: this.$route.params.id
    }
  }
}
</script>