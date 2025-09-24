<template>
  <Modal :active="active" @close="handleCancel">
    <div
      class=""
      id="staticBackdrop4"
      data-mdb-backdrop="static"
      data-mdb-keyboard="false"
      tabindex="-1"
      aria-labelledby="staticBackdropLabel"
    >
      <div class="model-width2">
        <div class="">
          <h2 class="text-center d-block textb border-bottom mt-4">Disperse ETH</h2>
          <div
            class="modal-body pt-0"
            :style="'max-height: 700px; overflow-x: auto;'"
          >
            <div
              v-for="field in fields"
              :key="field.name"
              class="form mb-3 text-left"
            >
              <textarea
                v-model="field.model"
                class="form-control"
                style="height: 300px;"
                @input="handleInput"
              ></textarea>
            </div>
            <div>
              <p :style="{ color: 'red' }">Total Amount: {{ totalAmount }}</p>
              <p :style="{ color: 'red' }">Current Balance: {{ currentBalance }}</p>
              <p :style="{ color: 'red' }">Remaining Balance: {{ remainingBalance }}</p>
            </div>
          </div>
          <div
            class="d-flex justify-content-between flex-wrap align-content-center my-2 mx-2"
          >
            <div class="col-xl-6 col-6 text-center">
              <a
                @click="handleCancel"
                class="btn btn-outline-black d-block me-2"
                data-mdb-dismiss="modal"
                >Cancel</a
              >
            </div>
            <div class="col-xl-6 col-6 d-flex text-center">
              <a @click="handleOk" class="btn btn-black d-block w-100 ms-2"
                >OK</a
              >
            </div>
          </div>
        </div>
      </div>
    </div>
  </Modal>
</template>

<script>
// @ is an alias to /src
import { mapGetters } from "vuex";
import Modal from "./Modal.vue";
import { utils } from "ethers";
export default {
  name: "DisperseModel",
  props: {
    callback: Function,
    active: {
      type: Boolean,
      required: true,
    },
    fields: {
      type: Array,
      required: true,
    },
  },
  components: {
    Modal,
  },
  computed: {
    ...mapGetters({
      accounts: 'accounts/list',
    }),
  },
  watch: {
    fields: {
      deep: true,
      handler: function () {
      },
    },
  },
  beforeDestroy() {},
  async mounted() {},
  methods: {
  handleInput(e) {
      const lines = e.target.value.split("\n");
      this.totalAmount = lines
        .reduce((acc, line) => {
          const parts = line.split(/[\t, ]+/); // Split by tabs, commas, or spaces
          const amount = parseFloat(parts[1]); // Assume the second part is the amount
          return acc + (isNaN(amount) ? 0 : amount); // Add valid numbers
        }, 0)
        .toFixed(3);

      if (this.accounts.length > 0 && this.accounts[0].balance) {
        const balanceEther = parseFloat(utils.formatEther(this.accounts[0].balance));
        this.currentBalance = balanceEther.toFixed(3);
        this.remainingBalance = (balanceEther - this.totalAmount).toFixed(3);
      } else {
        this.currentBalance = 0;
        this.remainingBalance = 0;
      }
    },
    handleCancel() {
      this.$emit("cancel");
      this.resetBalances();
    },
    handleOk() {
      if (this.callback) {
        this.callback();
      } else {
        this.$emit("ok");
      }
      this.resetBalances();
    },
    resetBalances() {
      this.totalAmount = 0;
      this.currentBalance = 0;
      this.remainingBalance = 0;
    }
  },
  data() {
    return {
      totalAmount: 0,
      currentBalance: 0,
      remainingBalance: 0,
    };
  },
};
</script>

<style scoped>
.model-width2 {
  max-width: 600px;
  margin: auto;
}
</style>
