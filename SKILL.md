---
name: create-vue-component
description: 创建一个使用组合式api和ts进行类型标注的Vue3组件,当你需要创建一个可复用的Vue3组件时，你可以使用组合式api和ts进行类型标注，这样可以提高代码的可读性和可维护性。

compatibility: Requires Vue 3 (or above) or Nuxt 3 (or above) project
---

# 创建可复用的Vue3组件

可复用的vue3组件,可以指定props、slots、emits、v-model等属性

在Vue.js中设计一个自定义组件的步骤：
1. 确定组件的名称
2. 确定组件的props、slots、emits、v-model等属性
3. 确定组件的功能,如果需要用到第三方组件库需要说明
4. 使用Vue的组合式api实现组件功能的核心逻辑、并使用ts进行类型标注。


```ts
/**
 * props 定义
 */
const props = withDefaults(defineProps<{props1: string, props2: number}>(),{props1: 'default1', props2: 100})

/**
 * emits 定义
 */
const emits = defineEmits<{(e: 'emit1', value: string): void}>()

/**
 * v-model 定义
 */

const modelValue=defineModel<T>()
const modelValue2=defineModel<T>('modelValue2',{default: 'default2',required: true})

```

### 规则

- 使用组合式api和ts
- class命名格式: `<component-name>-xxxx`


### 示例

自定义组件不使用第三方库组件,完全自定义的组件

```vue
<template>
  <text>{{ timeText }}</text>
</template>

<script setup lang="ts">
import dayjs from 'dayjs';

const props = withDefaults(defineProps<{ value?: string | Date | number | null, template?: string }>(), {
  template: 'YYYY-MM-DD HH:mm:ss',
})

const timeText = computed(() => {
  try {
    if (!props.value) {
      return '--'
    }
    return dayjs(props.value).format(props.template);
  } catch {
    return '未知时间';
  }
});
</script>

<style lang="scss" scoped></style>

```

借助第三方库组件实现功能,对第三方库组件进行二次封装

```vue
<template>
  <ion-toggle @ion-change="onChange" ref="toggleRef" :checked="checked" class="mhg-toggle">
    <template #default>
      <slot />
    </template>
  </ion-toggle>
</template>

<script setup lang='ts'>

const props = withDefaults(defineProps<{ checkedValue?: boolean | string | number, uncheckedValue?: boolean | string | number, validate?: Function, scale?: number }>(), { checkedValue: true, uncheckedValue: false, scale: 1 })

const modelValue = defineModel<boolean | string | number>()

const emit = defineEmits(['change'])

const toggleRef = ref()
if (!modelValue.value) modelValue.value = props.uncheckedValue

const checked = computed(() => {
  if (modelValue.value === props.checkedValue) {
    return true
  } else if (modelValue.value === props.uncheckedValue) {
    return false
  } else {
    return false
  }
})

const onChange = async (event: any) => {
  const bool = event.detail.checked
  if (props.validate) {
    toggleRef.value.$el.checked = modelValue.value
    await props.validate(bool)
  }
  if (bool) {
    modelValue.value = props.checkedValue
  } else {
    modelValue.value = props.uncheckedValue
  }
  emit('change', bool)
}

const width = computed(() => 50 * props.scale + 'px')
const height = computed(() => 25 * props.scale + 'px')

</script>
<style scoped lang='scss'>
ion-toggle::part(track) {
  width: v-bind(width);
  height: v-bind(height);
}
</style>
```