<script>
import 'bootstrap'

export default {
  data: function () {
    return {
      rates: {
        visaMaster: {
          receivable: [0, 1.0700, 1.0825, 1.0875, 1.0950, 1.0999, 1.1075, 1.1125, 1.1175, 1.1225, 1.1288, 1.1375, 1.1382, 1.1650, 1.1700, 1.1749, 1.1800, 1.1900, 1.1975, 1.2200, 1.2400, 1.2499],
          limit: [0, 0.06542056074766356, 0.07621247113163976, 0.08045977011494243, 0.08675799086757985, 0.09082643876716079, 0.09706546275395023, 0.101123595505618, 0.10514541387024601, 0.10913140311804015, 0.11410347271438703, 0.1208791208791209, 0.12141978562642775, 0.14163090128755362, 0.14529914529914523, 0.14886373308366674, 0.15254237288135586, 0.15966386554621848, 0.16492693110647183, 0.180327868852459, 0.19354838709677413, 0.19993599487959035]
        },
        eloAmex: {
          receivable: [0, 1.0800, 1.0900, 1.1000, 1.1050, 1.1150, 1.1250, 1.1300, 1.1400, 1.1450, 1.1475, 1.1575, 1.1655, 1.1750, 1.1775, 1.2050, 1.2100, 1.2150, 1.2455],
          limit: [0, 0.07407407407407418, 0.0825688073394496, 0.09090909090909094, 0.09502262443438914, 0.10313901345291476, 0.11111111111111116, 0.11504424778761058, 0.12280701754385959, 0.1266375545851528, 0.1285403050108932, 0.13606911447084236, 0.141999141999142, 0.14893617021276595, 0.15074309978768574, 0.1701244813278009, 0.17355371900826444, 0.17695473251028815, 0.19710959454034527]
        }
      },
      value: 1000,
      term: 1,
      limit: false,
      cardFlag: false,
      result: {
        willCharge: 0,
        willReceive: 0,
        portion: 0
      }
    }
  },
  mounted() {
    this.process()
  },
  computed: {
    maxTerm: function () {
      const selectedRates = this.cardFlag
          ? this.rates.eloAmex
          : this.rates.visaMaster

      return selectedRates.receivable.length - 1
    }
  },
  methods: {
    process: function () {
      this.term = Math.min(Number(this.term), this.maxTerm)

      const selectedRates = this.cardFlag
          ? this.rates.eloAmex
          : this.rates.visaMaster

      if (this.limit) {
        this.result = {
          willCharge: this.formatter(this.value),
          willReceive: this.formatter(this.value - (this.value * selectedRates.limit[this.term])),
          portion: this.formatter(this.value / this.term)
        }
      } else {
        this.result = {
          willCharge: this.formatter(this.value * selectedRates.receivable[this.term]),
          willReceive: this.formatter(this.value),
          portion: this.formatter((this.value * selectedRates.receivable[this.term]) / this.term)
        }
      }
    },
    formatter: function (e) {
      return Number(e).toLocaleString("pt-BR", {
        style: "currency",
        currency: "BRL"
      })
    },
    copy: function () {
      let flag = this.cardFlag ? 'Elo e Amex' : 'MasterCard e Visa'
      let e = `Simulador ML
Bandeiras consideradas: ${flag}
Será cobrado no cartão: ${this.result.willCharge}.
Você receberá: ${this.result.willReceive}.
Ser${this.term > 1 ? "ão" : "á"} ${this.term} parcela${this.term > 1 ? "s" : ""} de ${this.result.portion}`

      navigator.clipboard.writeText(e)
    }
  }
}
</script>

<template>
  <div class="text-bg-dark">
    <div class="col-6 offset-3">
      <div class="col-4 offset-4 pt-5">
        <img alt="Logo" class="img-fluid" src="../img/logo.png">
      </div>

      <div class="mb-3">
        <label for="exampleFormControlInput1" class="form-label">Valor: </label>
        <input type="number" class="form-control" v-model="value" @change="process">
      </div>

      <div class="col-12">
        <label class="form-label">Número de parcelas: </label>
        <input type="range" class="form-range" min="1" :max="maxTerm" v-model="term" @change="process">
        <h2 class="text-center">{{ term }}</h2>
      </div>

      <div class="form-check form-switch">
        <input class="form-check-input" type="checkbox" role="switch" v-model="limit" @change="process">
        <label class="form-check-label">
          Calcular {{ limit ? "a partir do limite" : "valor à receber" }}
        </label>
      </div>

      <div class="form-check form-switch">
        <input class="form-check-input" type="checkbox" role="switch" v-model="cardFlag" @change="process">
        <label class="form-check-label">
          Bandeira do cartão: {{ cardFlag ? "Elo e Amex" : "MasterCard e Visa" }}
        </label>
      </div>

      <div class="jumbotron">
        <h1 class="display-6">Detalhes da simulação</h1>
        <p class="lead">Bandeiras consideradas: {{ cardFlag ? "Elo e Amex" : "MasterCard e Visa" }}</p>
        <p class="lead">Será cobrado no cartão: {{ result.willCharge }}</p>
        <p class="lead">Você receberá: {{ result.willReceive }}</p>
        <hr class="my-4">
        <p>
          Ser{{ parseInt(term) === 1 ? "á" : "ão" }}
          {{ term }}
          parcela{{ parseInt(term) === 1 ? "" : "s" }}
          de {{ result.portion }}
        </p>
      </div>

      <p class="lead">
        <a class="btn btn-outline-primary btn-lg" role="button" @click="copy">Copiar</a>
      </p>
    </div>
  </div>
</template>

<style scoped>
</style>