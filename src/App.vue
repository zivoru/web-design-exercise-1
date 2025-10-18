<script setup>
import ChoiceDayBtn from './components/ChoiceDayBtn.vue'
import Info from './components/Info.vue'
</script>

<template>
  <div class="card">
    <div class="card-left">
      <div>
        <p style="font-size: 26px; font-weight: 600; line-height: 0.1;">Вторник</p>
        <p>20 июнь 2025</p>
        <p style="display: flex; align-items: center; gap: 5px; padding-top: 5px;">
          <img src="/location.svg" alt="location" width="17px">
          Москва
        </p>
      </div>
      <div>
        <img src="/sun.svg" alt="location" width="55px">
        <p style="font-size: 36px; font-weight: 800; line-height: 0.1;">29 °C</p>
        <p style="font-size: 20px; font-weight: 600;">Солнечно</p>
      </div>
    </div>
    <div class="card-right">
      <div>
        <Info name="ВЛАЖНОСТЬ" value="90%"/>
        <Info name="ОСАДКИ" value="0%"/>
        <Info name="ВЕТЕР" value="3 м/ч"/>
      </div>
      <div class="choice-day">
        <ChoiceDayBtn icon="/sun-dark.svg" day="Вт" deg="30" :active="true"/>
        <ChoiceDayBtn icon="/cloudy.svg" day="Ср" deg="22" :active="false"/>
        <ChoiceDayBtn icon="/rain.svg" day="Чт" deg="26" :active="false"/>
        <ChoiceDayBtn icon="/sun.svg" day="Пт" deg="26" :active="false"/>
      </div>
      <button class="change-city-btn">
        <img src="/location.svg" alt="location" width="20px">
        Изменить город
      </button>
    </div>
  </div>
</template>

<style scoped>
</style>
