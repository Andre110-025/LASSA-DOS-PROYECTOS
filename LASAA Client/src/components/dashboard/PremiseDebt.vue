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
});

const arrearData = ref(null);
const loading = ref(false);
const showPart = ref(false);
const partAmount = ref(null);

const getArrears = async () => {
  try {
    // loading.value = true;
    const response = await axios.get(
      `onpremisepayment/${props.appID}`
    );

    console.log(response);

    if (response.status === 200) {
      partAmount.value = null;
      arrearData.value = response.data;
      loading.value = false;
    }
  } catch (error) {
    console.log(error);
    loading.value = false;
  }
};

const startCredoFullPayment = () => {
  loading.value = true;
  const amount = arrearData.value['Total Fee'] + arrearData.value.ChargeFee;
  const transRef = generateRandomRef();

    const simpleMeta = {
      paymentFor: "Permit Bill",
      permitFee: arrearData.value['Total Fee'],
      appType: "Onpremise",
    }

    if (props.appID) {
      simpleMeta.customFields = [
        {
          variable_name: "applicationId",
          display_name: "application Id",
          value: Array.isArray(props.appID)
          ? props.appID.join(", ")
          : props.appID,
        }
      ]
    }

  const handler = window.CredoWidget.setup({
    key: arrearData.value.additionalInfoCredo,
    email: userDetails.userInfo.email,
    amount: amount * 100,
    currency: "NGN",
    renderSize: 0,
    channels: ["card", "bank"],
    reference: transRef,
    splitConfiguration: arrearData.value.split_settlement,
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
          // console.log("Metadata:", metadata);
          // window.location.href = response.callbackUrl
          setTimeout(() => emit("confirm"), 10000);
    
          toast.success("Your Application is being Processed", {
            position: toast.POSITION.TOP_CENTER,
          });
          toast.success("Payment Successful", {
            position: toast.POSITION.TOP_CENTER,
          });

          setTimeout(getArrears, 10000);
    },
  })

  handler.openIframe();
}

function payFull() {
  loading.value = true;
  const paystack = new PaystackPop();

  const amount = arrearData.value['Total Fee'] + arrearData.value.ChargeFee;

  // console.log(channelList(amount));

  paystack.newTransaction({
    key: import.meta.env.VITE_ENV_STRING + arrearData.value.additionalInfo,
    email: userDetails.userInfo.email,
    amount: amount * 100,
    channels: channelList(amount),
    metadata: {
      paymentFor: "Permit Bill",
      applicationId: props.appID,
      permitFee: arrearData.value['Total Fee'],
      appType: "Onpremise",
    },
    onSuccess: (transaction) => {
      console.log(transaction);
      const data = {
        reference_id: transaction.reference,
        payment_id: props.paymentID,
        type_ads: "Onpremise",
        payment_type: "Paystack",
      };

      toast.success("Payment Successful", {
        position: toast.POSITION.TOP_CENTER,
      });
      toast.success("Kindly check your mail", {
        position: toast.POSITION.TOP_CENTER,
      });

      setTimeout(getArrears, 7000);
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

const startCredoPartPayment = () => {
  if (partAmount.value > arrearData.value['Total Fee']) {
    toast.error("Amount Greater than arrears", {
      position: toast.POSITION.TOP_CENTER,
    });

    return
  }
  loading.value = true;
  console.log(getCharge());

  const amount = partAmount.value + getCharge();
  const transRef = generateRandomRef();

    const simpleMeta = {
      paymentFor: "Permit Bill",
      appType: "Onpremise",
      permitFee: partAmount.value,
    }

    if (props.appID) {
      simpleMeta.customFields = [
        {
          variable_name: "applicationId",
          display_name: "application Id",
          value: Array.isArray(props.appID)
          ? props.appID.join(", ")
          : props.appID,
        }
      ]
    }

    const handler = window.CredoWidget.setup({
      key: arrearData.value.additionalInfoCredo,
      email: userDetails.userInfo.email,
      amount: amount * 100,
      currency: "NGN",
      renderSize: 0,
      channels: ["card", "bank"],
      reference: transRef,
      splitConfiguration: arrearData.value.split_settlement,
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
          // console.log("Metadata:", metadata);
          // window.location.href = response.callbackUrl
          setTimeout(() => emit("confirm"), 10000);
    
          toast.success("Your Application is being Processed", {
            position: toast.POSITION.TOP_CENTER,
          });
          toast.success("Payment Successful", {
            position: toast.POSITION.TOP_CENTER,
          });

          showPart.value = false;
          setTimeout(getArrears, 7000);
      },
    })

    handler.openIframe();
}

function payPart() {
  if (partAmount.value > arrearData.value['Total Fee']) {
    toast.error("Amount Greater than arrears", {
      position: toast.POSITION.TOP_CENTER,
    });

    return
  }
  loading.value = true;
  const paystack = new PaystackPop();

  console.log(getCharge());

  const amount = partAmount.value + getCharge();

  // console.log(channelList(amount));

  paystack.newTransaction({
    key: import.meta.env.VITE_ENV_STRING + arrearData.value.additionalInfo,
    email: userDetails.userInfo.email,
    amount: amount * 100,
    channels: channelList(amount),
    metadata: {
      paymentFor: "Permit Bill",
      applicationId: props.appID,
      appType: "Onpremise",
      permitFee: partAmount.value,
    },
    onSuccess: (transaction) => {
      console.log(transaction);
      const data = {
        reference_id: transaction.reference,
        payment_id: props.paymentID,
        type_ads: "Onpremise",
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
      setTimeout(getArrears, 7000);
    },
    onCancel: () => {
      toast.error("Payment Cancelled", {
        position: toast.POSITION.TOP_CENTER,
      });
      loading.value = false;
    },
  });
}

getArrears();
</script>

<template>
  <GetData v-if="loading || !arrearData">Getting Arrears</GetData>
  <div v-else>
    <div class="flex py-6 gap-2" style="flex-direction: column">
      <div>
        <h6
          class="border-b-gray-300 border-b-2 text-lg font-semibold pb-2 mb-3"
        >
          On-Premise Permit Cost/Arrears
        </h6>
      </div>

      <div class="flex xs:flex-row items-center" v-if="arrearData">
        <p class="w-2/5 text-sm font-semibold">Permit Arrears</p>
        <p
          class="text-lg font-bold"
          v-text="formatCurrency(arrearData['Total Fee'])"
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
          :max="arrearData['Total Fee']"
          class="input max-w-xs"
          type="number"
          name="payableAmount"
          id="payableAmount"
        />
      </div>
    </div>

    <div
      v-if="!showPart && arrearData['Total Fee']"
      class="flex flex-row justify-center gap-4 pb-4"
    >
      <button
        class="p-3 bg-mainColor text-sm rounded-md text-white grow"
        @click="startCredoFullPayment()"
      >
        Pay Full
      </button>

      <button
        class="p-3 bg-mainColor text-sm rounded-md text-white grow"
        @click="showPart = true"
      >
        Pay Part
      </button>
    </div>

    <div v-else-if="showPart" class="flex flex-row gap-4 pb-4">
      <button
        class="p-3 bg-mainColor text-sm rounded-md text-white w-44"
        @click="startCredoPartPayment()"
        :disabled="partAmount < 10000 || partAmount > arrearData['Total Fee']"
      >
        Pay Amount
      </button>
    </div>
  </div>
</template>
