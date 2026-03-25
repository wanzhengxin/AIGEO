<script setup lang="ts">
import type { UpdateAgentConfigParams } from "@buildingai/service/consoleapi/ai-agent";

const props = defineProps<{
    state: UpdateAgentConfigParams;
}>();

const { t } = useI18n();

const platforms = [
    { label: "微信小店", value: "wechat" },
    { label: "抖音小店", value: "douyin" },
    { label: "淘宝天猫", value: "taobao" },
    { label: "京东商城", value: "jd" },
];

const extendedConfig = computed({
    get: () => props.state.thirdPartyIntegration?.extendedConfig || {},
    set: (value) => {
        if (!props.state.thirdPartyIntegration) {
            props.state.thirdPartyIntegration = {};
        }
        props.state.thirdPartyIntegration.extendedConfig = value;
    },
});

const variableMapping = computed({
    get: () => props.state.thirdPartyIntegration?.variableMapping || {},
    set: (value) => {
        if (!props.state.thirdPartyIntegration) {
            props.state.thirdPartyIntegration = {};
        }
        props.state.thirdPartyIntegration.variableMapping = value;
    },
});

const useExternalConversation = computed({
    get: () => props.state.thirdPartyIntegration?.useExternalConversation || false,
    set: (value) => {
        if (!props.state.thirdPartyIntegration) {
            props.state.thirdPartyIntegration = {};
        }
        props.state.thirdPartyIntegration.useExternalConversation = value;
    },
});

const thirdPartyIntegration = computed({
    get: () => props.state.thirdPartyIntegration || {},
    set: (value) => {
        props.state.thirdPartyIntegration = value;
    },
});
</script>

<template>
    <div class="space-y-4">
        <div class="bg-muted rounded-lg p-4">
            <h3 class="text-foreground mb-3 text-sm font-medium">
                {{ $t("ai-agent.backend.configuration.thirdPartyIntegration") }}
            </h3>

            <div class="space-y-3">
                <UFormGroup :label="$t('ai-agent.backend.configuration.platform')">
                    <USelect
                        v-model="extendedConfig.platform"
                        :items="platforms"
                        placeholder="请选择接入平台"
                        class="w-full"
                    />
                </UFormGroup>

                <UFormGroup :label="$t('ai-agent.backend.configuration.appId')">
                    <UInput
                        v-model="thirdPartyIntegration.appId"
                        :placeholder="$t('ai-agent.backend.configuration.appIdPlaceholder')"
                        class="w-full"
                    />
                </UFormGroup>

                <UFormGroup :label="$t('ai-agent.backend.configuration.apiKey')">
                    <UInput
                        v-model="thirdPartyIntegration.apiKey"
                        type="password"
                        :placeholder="$t('ai-agent.backend.configuration.apiKeyPlaceholder')"
                        class="w-full"
                    />
                </UFormGroup>

                <UFormGroup :label="$t('ai-agent.backend.configuration.baseURL')">
                    <UInput
                        v-model="thirdPartyIntegration.baseURL"
                        :placeholder="$t('ai-agent.backend.configuration.baseURLPlaceholder')"
                        class="w-full"
                    />
                </UFormGroup>
            </div>
        </div>

        <div class="bg-muted rounded-lg p-4">
            <h3 class="text-foreground mb-3 text-sm font-medium">
                {{ $t("ai-agent.backend.configuration.variableMapping") }}
            </h3>

            <div class="space-y-3">
                <UFormGroup :label="$t('ai-agent.backend.configuration.userIdMapping')">
                    <UInput
                        v-model="variableMapping.userId"
                        placeholder="userId"
                        class="w-full"
                    />
                    <template #hint> {{ $t("ai-agent.backend.configuration.userIdMappingHint") }} </template>
                </UFormGroup>

                <UFormGroup :label="$t('ai-agent.backend.configuration.messageMapping')">
                    <UInput
                        v-model="variableMapping.message"
                        placeholder="message"
                        class="w-full"
                    />
                    <template #hint> {{ $t("ai-agent.backend.configuration.messageMappingHint") }} </template>
                </UFormGroup>

                <UFormGroup :label="$t('ai-agent.backend.configuration.responseMapping')">
                    <UInput
                        v-model="variableMapping.response"
                        placeholder="response"
                        class="w-full"
                    />
                    <template #hint> {{ $t("ai-agent.backend.configuration.responseMappingHint") }} </template>
                </UFormGroup>
            </div>
        </div>

        <div class="bg-muted rounded-lg p-4">
            <h3 class="text-foreground mb-3 text-sm font-medium">
                {{ $t("ai-agent.backend.configuration.advancedSettings") }}
            </h3>

            <div class="space-y-3">
                <UFormGroup>
                    <UCheckbox
                        v-model="extendedConfig.enableWechat"
                        :label="$t('ai-agent.backend.configuration.enableWechat')"
                    />
                </UFormGroup>

                <UFormGroup>
                    <UCheckbox
                        v-model="extendedConfig.enableDouyin"
                        :label="$t('ai-agent.backend.configuration.enableDouyin')"
                    />
                </UFormGroup>

                <UFormGroup>
                    <UCheckbox
                        v-model="extendedConfig.enableTaobao"
                        :label="$t('ai-agent.backend.configuration.enableTaobao')"
                    />
                </UFormGroup>

                <UFormGroup>
                    <UCheckbox
                        v-model="extendedConfig.enableJD"
                        :label="$t('ai-agent.backend.configuration.enableJD')"
                    />
                </UFormGroup>

                <UFormGroup>
                    <UCheckbox
                        v-model="useExternalConversation"
                        :label="$t('ai-agent.backend.configuration.useExternalConversation')"
                    />
                    <template #hint> {{ $t("ai-agent.backend.configuration.useExternalConversationHint") }} </template>
                </UFormGroup>
            </div>
        </div>
    </div>
</template>
