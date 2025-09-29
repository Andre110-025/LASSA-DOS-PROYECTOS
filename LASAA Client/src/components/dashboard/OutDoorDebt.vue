<script setup>
import { ref, computed } from "vue";
import axios from "axios";
import GetData from "./GetData.vue";
import PaystackPop from "@paystack/inline-js";
import { useUserStore } from "../../stores/user";
import { useHelpers } from "../../helper";
import { toast } from "vue3-toastify";

const { formatCurrency, channelList, generateRandomRef } = useHelpers();
const { userDetails } = useUserStore();

const props = defineProps({
  appID: Number,
  paymentID: String,
  ownerId: String,
});

const permitCost = ref(null);
const arrearData = ref(null);
const loading = ref(false);
const showPart = ref(false);
const partAmount = ref(null);

const emits = defineEmits(['setArrears'])

const getPaymentInfo = async () => {
  try {
    loading.value = true;
    const response = await axios.get(`outdoorsignagepayment/${props.appID}`);

    console.log(response);

    if (response.status === 200) {
      permitCost.value = response.data;
      loading.value = false;
    }
  } catch (error) {
    console.log(error);
    loading.value = false;
  }
};

const getArrears = async () => {
  try {
    // loading.value = true;
    const response = await axios.get(`getoutdoorsignagearrears/${props.appID}`);

    console.log(response);

    if (response.status === 200) {
      arrearData.value = response.data;

      if (arrearData.value?.Total == 0) {
        emits('setArrears', false);
        console.log(arrearData.value?.Total);
      }
      loading.value = false;
    }
  } catch (error) {
    console.log(error);
    loading.value = false;
  }
};

const getAmount = () => {
  if (arrearData.value) {
    return arrearData.value.Total + arrearData.value.ChargeFee;
  } else {
    console.log(permitCost.value.Total + permitCost.value.ChargeFee);
    return permitCost.value.Total + permitCost.value.ChargeFee;
  }
};

const startFullCredoPayment = () => {
  loading.value = true;
  const transRef = generateRandomRef()

    const simpleMeta = {
      paymentFor: "Permit Bill",
      paymentId: props.paymentID,
      appType: "OutDoor Site",
      permitFee: arrearData.value?.Total || permitCost.value.Total,
    }

    if (props.appID) {
      simpleMeta.customFields = [
        {
          variable_name: "applicationId",
          display_name: "application Id",
          value: Array.isArray(props.appID) ? props.appID.join(", ") : props.appID,
        }
      ]
    }

    console.log(simpleMeta)

  const handler = window.CredoWidget.setup({
    key: permitCost.value.additionalInfoCredo,
    email: userDetails.userInfo.email,
    amount: getAmount() * 100,
    currency: "NGN",
    renderSize: 0,
    channels: ["card", "bank"],
    reference: transRef,
    splitConfiguration: permitCost.value.split_settlement,
    metadata: simpleMeta,
    callbackUrl: "https://merchant-test-line.netlify.app/successful",
    onClose: () => {
      console.log("Widget Closed");
      toast.error("Payment Cancelled", {
        position: toast.POSITION.TOP_CENTER,
      });
      loading.value = false;
    },
    callBack: (response) => {
      console.log("Successful Payment", response);
      // window.location.href = response.callbackUrl
      setTimeout(() => emit("confirm"), 7000);

      toast.success("Payment Successful", {
        position: toast.POSITION.TOP_CENTER,
      });
      toast.success("Kindly check your mail", {
        position: toast.POSITION.TOP_CENTER,
      });

      setTimeout(getPaymentInfo, 7000);
    },
  })

  handler.openIframe();
}

function payFull() {
  loading.value = true;
  const paystack = new PaystackPop();

  // const amount = (permitCost.value.Total) + permitCost.value.ChargeFee;

  // console.log(channelList(amount));

  paystack.newTransaction({
    key: import.meta.env.VITE_ENV_STRING + permitCost.value.additionalInfo,
    email: userDetails.userInfo.email,
    amount: getAmount() * 100,
    channels: channelList(getAmount()),
    metadata: {
      paymentFor: "Permit Bill",
      applicationId: props.appID,
      paymentId: props.paymentID,
      appType: "OutDoor Site",
      permitFee: arrearData.value?.Total || permitCost.value.Total,
    },
    onSuccess: (transaction) => {
      console.log(transaction);
      const data = {
        reference_id: transaction.reference,
        payment_id: props.paymentID,
        type_ads: "OutDoor Site",
        payment_type: "Paystack",
      };

      toast.success("Payment Successful", {
        position: toast.POSITION.TOP_CENTER,
      });
      toast.success("Kindly check your mail", {
        position: toast.POSITION.TOP_CENTER,
      });

      setTimeout(getPaymentInfo, 7000);
    },
    onCancel: () => {
      toast.error("Payment Cancelled", {
        position: toast.POSITION.TOP_CENTER,
      });
      loading.value = false;
    },
  });
}

const getCharge = () => {
  if (partAmount.value < 130000) {
    return partAmount.value * (2 / 100);
  } else {
    return 2000;
  }
};

const startPartCredoPayment = () => {
  loading.value = true;
  console.log(getCharge());
  const amount = partAmount.value + getCharge();
  const transRef = generateRandomRef()

    const simpleMeta = {
      paymentFor: "Permit Bill",
      paymentId: props.paymentID,
      appType: "OutDoor Site",
      permitFee: partAmount.value,
    }

    if (props.appID) {
      simpleMeta.customFields = [
        {
          variable_name: "applicationId",
          display_name: "application Id",
          value: Array.isArray(props.appID) ? props.appID.join(", ") : props.appID,
        }
      ]
    }

    const handler = window.CredoWidget.setup({
      key: permitCost.value.additionalInfoCredo,
      email: userDetails.userInfo.email,
      amount: amount * 100,
      currency: "NGN",
      renderSize: 0,
      channels: ["card", "bank"],
      reference: transRef,
      splitConfiguration: permitCost.value.split_settlement,
      metadata: simpleMeta,
      callbackUrl: "https://merchant-test-line.netlify.app/successful",
    onClose: () => {
      console.log("Widget Closed");
      toast.error("Payment Cancelled", {
        position: toast.POSITION.TOP_CENTER,
      });
      loading.value = false;
    },
    callBack: (response) => {
      console.log("Successful Payment", response);
      // window.location.href = response.callbackUrl
      setTimeout(() => emit("confirm"), 7000);

      toast.success("Payment Successful", {
        position: toast.POSITION.TOP_CENTER,
      });
      toast.success("Kindly check your mail", {
        position: toast.POSITION.TOP_CENTER,
      });

      showPart.value = false;

      setTimeout(getPaymentInfo, 7000);
    },
    })

    handler.openIframe();
}

function payPart() {
  loading.value = true;
  const paystack = new PaystackPop();

  console.log(getCharge());

  const amount = partAmount.value + getCharge();

  // console.log(channelList(amount));

  paystack.newTransaction({
    key: import.meta.env.VITE_ENV_STRING + permitCost.value.additionalInfo,
    email: userDetails.userInfo.email,
    amount: amount * 100,
    channels: channelList(amount),
    metadata: {
      paymentFor: "Permit Bill",
      applicationId: props.appID,
      paymentId: props.paymentID,
      appType: "OutDoor Site",
      permitFee: partAmount.value,
    },
    onSuccess: (transaction) => {
      console.log(transaction);
      const data = {
        reference_id: transaction.reference,
        payment_id: props.paymentID,
        type_ads: "OutDoor Site",
        payment_type: "Paystack",
      };

      toast.success("Payment Successful", {
        position: toast.POSITION.TOP_CENTER,
      });
      toast.success("Kindly check your mail", {
        position: toast.POSITION.TOP_CENTER,
      });

      showPart.value = false;

      // console.log(data);
      // getPaymentInfo();
      setTimeout(getPaymentInfo, 7000);
    },
    onCancel: () => {
      toast.error("Payment Cancelled", {
        position: toast.POSITION.TOP_CENTER,
      });
      loading.value = false;
    },
  });
}

const checkForArrears = computed(() => {
  if (arrearData.value) {
    return arrearData.value.Total > 1 ? true : false; 
  } else {
    return true;
  }
})

getPaymentInfo();
getArrears();
</script>

<template>
  <GetData v-if="loading">Getting Arrears</GetData>
  <div v-else>
    <div class="flex p-6 gap-2" style="flex-direction: column">
      <div>
        <h6
          class="border-b-gray-300 border-b-2 text-lg font-semibold pb-2 mb-3"
        >
          Outdoor Site Permit Cost/Arrears
        </h6>
      </div>

      <div class="flex xs:flex-row items-center" v-if="arrearData">
        <p class="w-2/5 text-sm font-semibold">Permit Arrears</p>
        <p
          class="text-lg font-bold"
          v-text="formatCurrency(arrearData.Total)"
        ></p>
      </div>

      <div class="flex xs:flex-row items-center" v-else>
        <p class="w-2/5 text-sm font-semibold">Permit Cost</p>
        <p
          class="text-lg font-bold"
          v-text="formatCurrency(permitCost.Total)"
        ></p>
      </div>

      <div class="inputHolder px-0" v-if="showPart">
        <label
          class="text-base text-start mb-2.5 font-semibold text-mainColor"
          for="payableAmount"
          >Enter Amount <i class="text-xs font-normal">(not less NGN 10,000)</i></label
        >
        <input
          v-model="partAmount"
          class="input max-w-xs"
          type="number"
          name="payableAmount"
          id="payableAmount"
        />
      </div>
    </div>

    <div v-if="ownerId === userDetails.userInfo.id && checkForArrears">
      <div
        v-if="!showPart"
        class="flex flex-row justify-center gap-4 pb-4 px-6"
      >
        <button
          class="p-3 bg-mainColor text-sm rounded-md text-white grow"
          @click="startFullCredoPayment()"
        >
          Pay Full
        </button>

        <button
          class="p-3 bg-mainColor text-sm rounded-md text-white grow"
          @click="showPart = true"
          v-if="permitCost?.first_pay && arrearData?.Total > 10000"
        >
          Pay Part
        </button>
      </div>

      <div v-else-if="showPart" class="flex flex-row gap-4 pb-4 px-6">
        <button
          class="p-3 bg-mainColor text-sm rounded-md text-white w-44"
          @click="startPartCredoPayment()"
          :disabled="partAmount < 10000 || partAmount > arrearData.Total"
        >
          Pay Amount
        </button>
      </div>
    </div>
  </div>
</template>
