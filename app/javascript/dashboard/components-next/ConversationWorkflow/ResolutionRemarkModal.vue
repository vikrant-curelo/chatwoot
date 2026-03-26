<script setup>
import { ref, computed } from 'vue';
import { useI18n } from 'vue-i18n';
import Dialog from 'dashboard/components-next/dialog/Dialog.vue';
import TextArea from 'next/textarea/TextArea.vue';

const emit = defineEmits(['submit']);

const { t } = useI18n();

const dialogRef = ref(null);
const remark = ref('');
const conversationContext = ref(null);

const isRemarkValid = computed(() => remark.value.trim().length > 0);

const open = (context = null) => {
  conversationContext.value = context;
  remark.value = '';
  dialogRef.value?.open();
};

const close = () => {
  dialogRef.value?.close();
  conversationContext.value = null;
  remark.value = '';
};

const handleConfirm = () => {
  if (!isRemarkValid.value) return;

  emit('submit', {
    remark: remark.value.trim(),
    context: conversationContext.value,
  });
  close();
};

defineExpose({ open, close });
</script>

<template>
  <Dialog
    ref="dialogRef"
    width="lg"
    :title="t('CONVERSATION.RESOLUTION_REMARK.MODAL.TITLE')"
    :description="t('CONVERSATION.RESOLUTION_REMARK.MODAL.DESCRIPTION')"
    :confirm-button-label="
      t('CONVERSATION.RESOLUTION_REMARK.MODAL.ACTIONS.RESOLVE')
    "
    :cancel-button-label="
      t('CONVERSATION.RESOLUTION_REMARK.MODAL.ACTIONS.CANCEL')
    "
    :disable-confirm-button="!isRemarkValid"
    @confirm="handleConfirm"
  >
    <div class="flex flex-col gap-2">
      <label class="mb-0.5 text-sm font-medium text-n-slate-12">
        {{ t('CONVERSATION.RESOLUTION_REMARK.MODAL.LABEL') }}
      </label>
      <TextArea
        v-model="remark"
        class="w-full"
        :placeholder="t('CONVERSATION.RESOLUTION_REMARK.MODAL.PLACEHOLDER')"
      />
    </div>
  </Dialog>
</template>
