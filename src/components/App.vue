<script>
import 'bootstrap'

export default {
  data: function () {
    return {
      rates: {
        visaMaster: {
          receivable: [0, 1.0988, 1.1146, 1.1265, 1.1265, 1.1338, 1.1405, 1.1486, 1.1536, 1.1587, 1.1650, 1.1675, 1.1731, 1.2071, 1.2147, 1.2218, 1.2282, 1.2361, 1.2412],
          limit: [0, 0.08991627229705135, 0.102817154136013, 0.11229471815357306, 0.11229471815357306, 0.11801023108131936, 0.12319158263919339, 0.1293748911718614, 0.13314840499306513, 0.13696383878484508, 0.14163090128755362, 0.14346895074946464, 0.14755775296223683, 0.17156822135697125, 0.17675146126615615, 0.18153543951546902, 0.18580035824784236, 0.19100396408057596, 0.1943280696100549]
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