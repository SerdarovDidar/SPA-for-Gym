<template>
  <div class="page-wrapper">
    <header
      class="sticky-header"
      :class="{ 'header-urgent': isUrgent && !isExpired }"
    >
      <div class="header-content">
        <p class="header-text">Успейте открыть пробную неделю</p>
        <div
          class="timer-display"
          :class="{
            'timer-pulse': isUrgent && !isExpired,
            'timer-expired': isExpired,
          }"
        >
          {{ formattedTime }}
        </div>
      </div>
    </header>

    <main class="main-container">
      <div class="content-wrapper">
        <h1 class="page-title">
          Выбери подходящий для себя <span class="highlight">тариф</span>
        </h1>

        <div class="split-layout">
          <div class="col-image">
            <div class="image-placeholder">
              <img src="../public/man.png" alt="Man" class="man-image" />
            </div>
          </div>

          <div class="col-tariffs">
            <div class="tariffs-grid">
              <div
                class="tariff-card card-forever"
                :class="{ selected: selectedTariffId === 0 }"
                @click="selectTariff(0)"
              >
                <div class="badge discount" v-if="!isExpired">-70%</div>
                <div class="badge-hit">хит!</div>

                <div class="card-content-main">
                  <div class="left-part">
                    <h3 class="card-title-main">Навсегда</h3>
                    <div
                      class="price-big"
                      :class="{ 'shake-price': justExpired }"
                    >
                      {{ isExpired ? "18 990" : "5 990" }} ₽
                    </div>
                    <div class="old-price-main" v-if="!isExpired">18 990 ₽</div>
                  </div>
                  <div class="right-part">
                    Для тех, кто хочет всегда быть в форме и поддерживать
                    здоровье
                  </div>
                </div>
              </div>

              <div
                v-for="tariff in tariffs.slice(1)"
                :key="tariff.id"
                :class="[
                  'tariff-card',
                  getTariffClass(tariff.id),
                  { selected: selectedTariffId === tariff.id },
                ]"
                @click="selectTariff(tariff.id)"
              >
                <div class="badge discount" v-if="!isExpired">
                  -{{ tariff.discount }}%
                </div>

                <div class="card-content-vertical">
                  <h3 class="card-title-sub">{{ tariff.name }}</h3>
                  <div
                    class="price-medium"
                    :class="{ 'shake-price': justExpired }"
                  >
                    {{
                      isExpired
                        ? formatPrice(tariff.fullPrice)
                        : formatPrice(tariff.price)
                    }}
                    ₽
                  </div>
                  <div class="old-price-sub" v-if="!isExpired">
                    {{ formatPrice(tariff.fullPrice) }} ₽
                  </div>
                  <div class="card-desc-sub">{{ tariff.desc }}</div>
                </div>
              </div>
            </div>

            <div class="actions-block">
              <div class="info-msg">
                <span class="info-icon">!</span>
                <p>
                  Следуя плану на 3 месяца и более, люди получают в 2 раза
                  лучший результат, чем за 1 месяц.
                </p>
              </div>

              <div
                class="checkbox-wrapper"
                :class="{ 'checkbox-error': showCheckboxError }"
              >
                <label class="custom-checkbox">
                  <input
                    type="checkbox"
                    v-model="isChecked"
                    @change="showCheckboxError = false"
                  />
                  <span class="checkmark"></span>
                  <span class="label-text">
                    Я согласен с <a href="#">офертой рекуррентных платежей</a> и
                    <a href="#">Политикой конфиденциальности</a>
                  </span>
                </label>
              </div>

              <button @click="handleBuy" class="btn-buy">
                <span class="shine-effect"></span>
                Купить
              </button>

              <p class="disclaimer">
                Нажимая кнопку «Купить», Пользователь соглашается на разовое
                списание денежных средств в размере выбранного тарифа.
              </p>
            </div>
          </div>
        </div>

        <div class="guarantee-block">
          <div class="guarantee-badge">Гарантия возврата 30 дней</div>
          <p>
            Мы уверены, что наш план сработает для тебя и ты увидишь видимые
            результаты уже через 4 недели!
          </p>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from "vue";

const tariffs = ref([
  {
    id: 0,
    name: "Навсегда",
    price: 5990,
    fullPrice: 18990,
    discount: 70,
    desc: "Всегда быть в форме",
  },
  {
    id: 1,
    name: "3 месяца",
    price: 1990,
    fullPrice: 3990,
    discount: 50,
    desc: "Привести тело в порядок",
  },
  {
    id: 2,
    name: "1 месяц",
    price: 990,
    fullPrice: 1690,
    discount: 40,
    desc: "Получить первые результаты",
  },
  {
    id: 3,
    name: "1 неделя",
    price: 690,
    fullPrice: 990,
    discount: 30,
    desc: "Чтобы просто начать",
  },
]);

const selectedTariffId = ref(0);
const isChecked = ref(false);
const showCheckboxError = ref(false);
const justExpired = ref(false);

// tIMER
const initialTime = 2 * 60;
const timeLeft = ref(initialTime);
const isExpired = computed(() => timeLeft.value <= 0);
const isUrgent = computed(() => timeLeft.value <= 30 && timeLeft.value > 0);

const formattedTime = computed(() => {
  const m = Math.floor(timeLeft.value / 60)
    .toString()
    .padStart(2, "0");
  const s = (timeLeft.value % 60).toString().padStart(2, "0");
  return `${m} : ${s}`;
});

const getTariffClass = (id) => {
  const classes = {
    1: "card-three-months",
    2: "card-one-month",
    3: "card-one-week",
  };
  return classes[id] || "";
};

const formatPrice = (val) =>
  val.toString().replace(/\B(?=(\d{3})+(?!\d))/g, " ");

onMounted(() => {
  const timer = setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--;
    } else {
      clearInterval(timer);
    }
  }, 1000);
});

watch(isExpired, (val) => {
  if (val) {
    justExpired.value = true;
    setTimeout(() => (justExpired.value = false), 600);
  }
});

const selectTariff = (id) => (selectedTariffId.value = id);

const handleBuy = () => {
  if (!isChecked.value) {
    showCheckboxError.value = true;
    setTimeout(() => (showCheckboxError.value = false), 500);
    return;
  }
  alert(
    "Переход к оплате тарифа: " +
      tariffs.value.find((t) => t.id === selectedTariffId.value).name,
  );
};
</script>
