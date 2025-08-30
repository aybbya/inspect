<script setup lang="tsx">
import ActionCard from '@/components/ActionCard.vue';
import GapList from '@/components/GapList';
import { message } from '@/utils/discrete';
import {
  getAppInfo,
  getDevice,
  getGkdAppInfo,
  getNodeLabel,
  getNodeStyle,
} from '@/utils/node';
import { copy, delay } from '@/utils/others';
import type { TreeInst } from 'naive-ui';
import type { HTMLAttributes, ShallowRef } from 'vue';
import { useSnapshotStore } from './snapshot';
import { NDropdown } from 'naive-ui';

const router = useRouter();

const snapshotStore = useSnapshotStore();
const { updateFocusNode, focusNode, focusTime } = snapshotStore;
const snapshot = snapshotStore.snapshot as ShallowRef<Snapshot>;
const rootNode = snapshotStore.rootNode as ShallowRef<RawNode>;
addNodePaths(rootNode.value)

// 右键菜单状态
const showContextMenu = ref(false);
const contextMenuOptions = ref<Array<{ label: string; key: string }>>([]);
const contextMenuPosition = ref({ x: 0, y: 0 });
const contextMenuNode = ref<RawNode | null>(null);

let lastClickId = Number.NaN;
const expandedKeys = shallowRef<number[]>([]);
const selectedKeys = shallowRef<number[]>([]);
watch([() => focusNode.value, () => focusTime.value], async () => {
  if (!focusNode.value) return;
  const key = focusNode.value.id;
  nextTick().then(async () => {
    await delay(300);
    if (key === focusNode.value?.id) {
      if (lastClickId === key) {
        lastClickId = Number.NaN;
        return;
      }
      const item = document.querySelector<HTMLElement>(
        `[data-node-id="${key}"]`,
      );
      if (!item) return;
      selectedKeys.value = [key];
      item.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }
  });
  let parent = focusNode.value.parent;
  if (!parent) {
    return;
  }
  const s = new Set(expandedKeys.value);
  while (parent) {
    s.add(parent.id);
    parent = parent.parent;
  }
  if (
    s.size == expandedKeys.value.length &&
    expandedKeys.value.every((v) => s.has(v))
  ) {
    return;
  }
  expandedKeys.value = [...s];
});

/**
 * 为树形结构节点添加路径（如 android.widget.FrameLayout[1]/android.widget.LinearLayout[1]）
 * @param {Object} node 当前节点
 * @param {string} parentPath 父节点的路径（根节点传空字符串）
 * @param {number} indexInParent 当前节点在父节点children中的索引（0-based）
 */
function addNodePaths(node, parentPath = '', indexInParent = 0) {
  // 1. 获取当前节点的类型（从attr.name中提取）
  const nodeName = node.attr?.name || 'Unknown';
  
  // 2. 计算当前节点的索引（1-based，符合示例格式）
  const currentIndex = parentPath ? indexInParent + 1 : 1;
  
  // 3. 构造当前节点的路径
  const currentPath = parentPath 
    ? `${parentPath}/${nodeName}[${currentIndex}]` 
    : `${nodeName}[${currentIndex}]`;
  
  // 4. 给节点添加path属性
  node.path = currentPath;
  
  // 5. 递归处理子节点（如果有）
  if (node.children && Array.isArray(node.children)) {
    node.children.forEach((child, i) => {
      addNodePaths(child, currentPath, i); // 传递当前路径和子节点索引（0-based）
    });
  }
}


const treeRef = shallowRef<TreeInst>();

const treeFilter = (pattern: string, node: RawNode) => {
  return node.id === focusNode.value?.id;
};

// 处理节点右键事件
const handleNodeContextMenu = (e: MouseEvent, node: RawNode) => {
  e.preventDefault();
  contextMenuNode.value = node;
  contextMenuPosition.value = { x: e.clientX, y: e.clientY };
  
  contextMenuOptions.value = [
    { label: '复制节点ID', key: 'copyId' },
    { label: '复制节点文本', key: 'copyText' },
    { label: '复制节点全部路径', key: 'copyProps' },
  ];
  
  showContextMenu.value = true;
};

// 处理菜单选择
const handleContextMenuSelect = (key: string) => {
  if (!contextMenuNode.value) return;
  
  switch (key) {
    case 'copyId':
      copy(String(contextMenuNode.value.id));
      break;
    case 'copyText':
      copy(contextMenuNode.value.text || '');
      break;
    case 'copyProps':
      console.log(contextMenuNode.value);
      copy(contextMenuNode.value.path || '');
      break;
  }
  
  showContextMenu.value = false;
};

const treeNodeProps = (info: {
  option: RawNode;
}): HTMLAttributes & Record<string, unknown> => {
  const style = getNodeStyle(info.option, focusNode.value);
  return {
    onClick: () => {
      lastClickId = info.option.id;
      updateFocusNode(info.option);
    },
    onContextmenu: (e: MouseEvent) => {
      e.preventDefault();
      handleNodeContextMenu(e, info.option);
    },
    style: {
      '--n-node-text-color': style.color,
      ...style,
    },
    class: 'whitespace-nowrap',
    'data-node-id': String(info.option.id),
  };
};

const renderLabel = (info: {
  option: RawNode;
  checked: boolean;
  selected: boolean;
}) => {
  return getNodeLabel(info.option);
};

const deviceName = computed(() => {
  return `${getDevice(snapshot.value).manufacturer} Android ${getDevice(snapshot.value).release || ``}`;
});

const isSystem = computed(() => {
  return getAppInfo(snapshot.value).isSystem;
});
const activityId = computed(() => {
  const v = snapshot.value.activityId;
  const appId = snapshot.value.appId;
  if (!v || !appId) return '';
  if (v.startsWith(appId) && v[appId.length] === '.') {
    return v.substring(appId.length);
  }
  return v;
});

const onDelete = async () => {
  message.success(`删除成功,即将回到首页`);
  await delay(2000);
  router.replace({
    path: `/`,
  });
};
const gkdVersionName = computed(() => {
  const v = getGkdAppInfo(snapshot.value).versionName;
  return v ? `GKD@${v}` : undefined;
});
</script>

<template>
  <div flex flex-col overflow-hidden>
    <div flex items-center px-8px>
      <GapList class="flex flex-wrap items-center gap-8px gkd_code">
        <template #gap>
          <div w-1px bg-gray h-12px />
        </template>
        <NTooltip>
          <template #trigger>
            <div @click="copy(deviceName)">
              {{ deviceName }}
            </div>
          </template>
          设备名称
        </NTooltip>

        <NTooltip>
          <template #trigger>
            <div
              :class="{
                'opacity-50': !gkdVersionName,
              }"
            >
              {{ gkdVersionName || 'null' }}
            </div>
          </template>
          GKD 版本
        </NTooltip>

        <div flex items-center gap-2px max-w-120px>
          <NTooltip v-if="isSystem">
            <template #trigger>
              <SvgIcon name="system" />
            </template>
            {{ `${getAppInfo(snapshot).name} 是一个系统应用` }}
          </NTooltip>
          <NTooltip>
            <template #trigger>
              <div @click="copy(getAppInfo(snapshot).name)">
                {{ getAppInfo(snapshot).name }}
              </div>
            </template>
            应用名称
          </NTooltip>
        </div>

        <NTooltip>
          <template #trigger>
            <div @click="copy(getAppInfo(snapshot).versionName)">
              {{ getAppInfo(snapshot).versionName }}
            </div>
          </template>
          版本名称
        </NTooltip>

        <NTooltip>
          <template #trigger>
            <div @click="copy(getAppInfo(snapshot).versionCode.toString())">
              {{ getAppInfo(snapshot).versionCode }}
            </div>
          </template>
          版本代码
        </NTooltip>

        <NTooltip>
          <template #trigger>
            <div @click="copy(snapshot.appId)">
              {{ snapshot.appId }}
            </div>
          </template>
          应用ID
        </NTooltip>

        <NTooltip>
          <template #trigger>
            <div
              :class="{
                'opacity-50': !activityId,
              }"
              @click="copy(activityId)"
            >
              {{ activityId || 'null' }}
            </div>
          </template>
          界面ID
        </NTooltip>
      </GapList>
      <div flex-1 />
      <ActionCard
        class="ml-8px"
        :snapshot="snapshot"
        :showPreview="false"
        @delete="onDelete"
      />
    </div>
    <div h-1px mt-4px bg="#efeff5" />

    <NScrollbar xScrollable class="flex-1">
      <NTree
        ref="treeRef"
        v-model:expandedKeys="expandedKeys"
        v-model:selectedKeys="selectedKeys"
        class="mb-24px mr-24px"
        virtualScroll
        showLine
        blockLine
        keyField="id"
        :data="[rootNode as any]"
        :filter="(treeFilter as any)"
        :nodeProps="(treeNodeProps as any)"
        :renderLabel="(renderLabel as any)"
      />
    </NScrollbar>
    
    <!-- 右键菜单 -->
    <NDropdown
      :show="showContextMenu"
      :options="contextMenuOptions"
      :x="contextMenuPosition.x"
      :y="contextMenuPosition.y"
      placement="bottom-start"
      @clickoutside="showContextMenu = false"
      @select="handleContextMenuSelect"
    />
  </div>
</template>
