<template>
  <div class="container" v-if="!gameEnded">
    <h1 class="question">{{ currentQuestion.question }}</h1>
    <div class="info">
      <p>Question {{ currentIndex + 1 }} of 5</p>
      <p>Score: {{ score }}</p>
    </div>

    <div class="answers">
      <ul>
        <li v-for="(item, index) in currentQuestion.answers" @click="select(item.correct)" :style="showResults
          ? { border: item.correct ? '1px solid green' : '1px solid red' }
          : {}
          ">{{ item.text }}</li>
      </ul>
    </div>

    <div class="progress-bar">
      <div class="progress" :style="{ width: progress + '%' }"></div>
    </div>
  </div>

  <Result v-else :score="score" :total="data.length" @restart="restart"/>

</template>

<script lang="ts" setup>
import Result from './Result.vue'
import { ref } from 'vue'
import { computed } from 'vue'
import data from '../assets/data.json'

interface Question {
  id: number
  question: string
  answers: { text: string, correct: boolean }[]
}

let currentIndex = ref<number>(0)
const score = ref<number>(0)
const currentQuestion = computed<Question>(() => {
  return data[currentIndex.value]
})
const showResults = ref<boolean>(false)
const gameEnded=ref<boolean>(false)

function select(selectedAnswer: boolean): void {
  if (selectedAnswer) {
    score.value++
  }
  showResults.value = true

  setTimeout(() => {
    showResults.value = false
    if (currentIndex.value < data.length - 1) currentIndex.value++
    else gameEnded.value=true

  }, 1000)
}

const progress = computed<number>(() => {
  return (currentIndex.value / data.length) * 100
})

function restart():void{
  gameEnded.value=false
  currentIndex.value=0
  score.value=0
}
</script>

<style>
.container {
  max-width: 500px;
  margin: 40px auto;
  background: #ffffff;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  font-family: sans-serif;
}

.question {
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 10px;
}

.info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
  color: #666;
  font-size: 14px;
}

.answers ul {
  list-style: none;
  padding: 0;
}

.answers ul li {
  background: #f7f7f7;
  padding: 14px;
  margin-bottom: 12px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.2s ease;
  border: 1px solid transparent;
}

.answers ul li:hover {
  background: #e8f1ff;
  border-color: #4a90e2;
}

.progress-bar {
  width: 100%;
  height: 10px;
  background: #ddd;
  border-radius: 5px;
  margin-top: 25px;
  overflow: hidden;
}

.progress {
  height: 100%;
  width: 0%;
  background: #4a90e2;
  transition: width 0.3s ease;
}
</style>