<template>
    <div class="result-container">
        <h1>Quiz Results</h1>
        <div class="results">
            <h2>Your score is {{ props.score }} out of {{ props.total }}</h2>
            <p>{{message}}</p>
        </div>
        <button @click="emits('restart')">Restart</button>
    </div>


</template>

<script setup lang="ts">
import remarks from "../assets/remarks.json"
import { computed, ref } from "vue";

const message = ref<string>('')
const props = defineProps<{
    score: number
    total: number
}>()

const emits = defineEmits<{
    (e: 'restart'): void
}>()

const percentage = computed(() => {
    return (props.score / props.total) * 100
})

if (percentage.value >= 90) {
    message.value = remarks[0]
}
else if (percentage.value >= 80) {
    message.value = remarks[1]
}
else if (percentage.value >= 70) {
    message.value = remarks[2]
}
else if (percentage.value >= 60) {
    message.value = remarks[3]
}
else if (percentage.value >= 50) {
    message.value = remarks[4]
}
else if (percentage.value < 50) {
    message.value = remarks[5]
}
else {
    message.value = "There is some issue."
}
</script>

<style>
.result-container {
    max-width: 400px;
    margin: 80px auto;
    padding: 30px;
    background: #ffffff;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    text-align: center;
    font-family: Arial, sans-serif;
}

.result-container h1 {
    margin-bottom: 20px;
    font-size: 28px;
    color: #333;
}

.results {
    background: #f7f7f7;
    padding: 20px;
    border-radius: 10px;
    margin-bottom: 25px;
}

.results h2 {
    margin-bottom: 10px;
    font-size: 22px;
    color: #444;
}

.results p {
    font-size: 16px;
    color: #666;
}

.result-container button {
    background: #4CAF50;
    color: white;
    border: none;
    padding: 12px 25px;
    font-size: 16px;
    border-radius: 8px;
    cursor: pointer;
    transition: 0.2s ease;
}

.result-container button:hover {
    background: #45a049;
}
</style>