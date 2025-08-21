<script setup lang="ts">
import { ref, computed, watch } from "vue";
import { X, ArrowLeft, ArrowRight } from "lucide-vue-next";
import { dayNames } from "../constants/dayNames.constant";
import { monthNames } from "../constants/monthNames.constant";
import { localizedMonths } from "../constants/localizedMonths.constant";
import { localizedDays } from "../constants/localizedDays.constant";

const isModalCalendar = ref<boolean>(false);

const todayDate = new Date();

const selectedDate = ref<Date>(new Date());

const currentDate = ref<Date>(
	new Date(todayDate.getFullYear(), todayDate.getMonth(), 1)
);

const computedMonth = computed(() => currentDate.value.getMonth());
const computedYear = computed(() => currentDate.value.getFullYear());

const currentLocale = ref<"ru" | "en">("ru");

const toggleLocale = () => {
	currentLocale.value = currentLocale.value === "ru" ? "en" : "ru";
};

watch(
	currentLocale,
	newLocale => {
		dayNames.splice(0, dayNames.length, ...localizedDays[newLocale]);
		monthNames.splice(0, monthNames.length, ...localizedMonths[newLocale]);
	},
	{ immediate: true }
);

interface Props {
	modelValue?: string;
}

const props = defineProps<Props>();

const parseInputDate = (dateStr: string | undefined): Date => {
	if (!dateStr) return new Date();
	const [year, month, day] = dateStr.split("-").map(Number);
	return new Date(year, month - 1, day);
};

watch(
	() => props.modelValue,
	newVal => {
		const parsedDate = parseInputDate(newVal);
		selectedDate.value = new Date(parsedDate);
		currentDate.value = new Date(
			parsedDate.getFullYear(),
			parsedDate.getMonth(),
			1
		);
	},
	{ immediate: true }
);

const daysInMonth = computed(() => {
	return new Date(computedYear.value, computedMonth.value + 1, 0).getDate();
});

const firstDayOffset = computed(() => {
	const firstDay = new Date(
		computedYear.value,
		computedMonth.value,
		1
	).getDay();
	return firstDay === 0 ? 6 : firstDay - 1;
});

const calendarGrid = computed(() => {
	const days = [];

	for (let i = 0; i < firstDayOffset.value; i++) {
		days.push({ date: null });
	}

	for (let day = 1; day <= daysInMonth.value; day++) {
		days.push({ date: day });
	}

	return days;
});

const isToday = (day: number) => {
	return (
		day === todayDate.getDate() &&
		computedMonth.value === todayDate.getMonth() &&
		computedYear.value === todayDate.getFullYear()
	);
};

const isSelected = (day: number) => {
	return (
		day === selectedDate.value.getDate() &&
		computedMonth.value === selectedDate.value.getMonth() &&
		computedYear.value === selectedDate.value.getFullYear()
	);
};

const changePrevMonth = () => {
	currentDate.value = new Date(computedYear.value, computedMonth.value - 1, 1);
};

const changeNextMonth = () => {
	currentDate.value = new Date(computedYear.value, computedMonth.value + 1, 1);
};

const changeDay = (day: number) => {
	selectedDate.value = new Date(computedYear.value, computedMonth.value, day);
};

const goToSelectedDate = () => {
	currentDate.value = new Date(
		selectedDate.value.getFullYear(),
		selectedDate.value.getMonth(),
		1
	);
};
</script>

<template>
	<button
		@click="isModalCalendar = !isModalCalendar"
		class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 z-10 px-8 py-4 text-2xl border-2 border-black rounded-2xl bg-white text-black hover:scale-105 transition-all duration-300 shadow-lg hover:shadow-xl animate-pulse hover:animate-none"
	>
		{{ isModalCalendar ? "Закрыть" : "Открыть календарь" }}
	</button>

	<div
		v-show="isModalCalendar"
		class="fixed inset-0 bg-black/40 z-40"
		@click="isModalCalendar = false"
	></div>

	<transition name="modal">
		<div
			v-show="isModalCalendar"
			class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 z-50 w-80 bg-white rounded-2xl shadow-2xl overflow-hidden pt-5"
			@click.stop
		>
			<div class="flex items-center justify-between p-4 text-black">
				<button
					@click="changePrevMonth"
					class="p-1 hover:bg-white hover:bg-opacity-20 rounded-full transition"
				>
					<ArrowLeft />
				</button>

				<h3 class="font-semibold">
					{{ monthNames[computedMonth] }} {{ computedYear }}
				</h3>

				<div class="flex items-center gap-1">
					<button
						@click="toggleLocale"
						class="px-2 py-1 text-xs font-medium text-gray-600 hover:bg-gray-200 rounded transition"
						:title="`Текущий язык: ${currentLocale}`"
					>
						{{ currentLocale.toUpperCase() }}
					</button>

					<button
						@click="goToSelectedDate"
						class="p-1 hover:bg-gray-200 rounded-full transition text-gray-600"
					>
						<svg
							xmlns="http://www.w3.org/2000/svg"
							class="w-4 h-4"
							fill="none"
							viewBox="0 0 24 24"
							stroke="currentColor"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M8 7h8m0 0v8m0-8L8 15"
							/>
						</svg>
					</button>
					<button
						@click="changeNextMonth"
						class="p-1 hover:bg-white hover:bg-opacity-20 rounded-full transition"
					>
						<ArrowRight />
					</button>
				</div>
			</div>

			<div
				class="grid grid-cols-7 text-center text-xs font-medium text-gray-500 bg-gray-50 py-2"
			>
				<div v-for="day in dayNames" :key="day">{{ day }}</div>
			</div>

			<div class="grid grid-cols-7 p-2">
				<div
					v-for="(cell, index) in calendarGrid"
					:key="index"
					class="aspect-square flex items-center justify-center text-sm transition-all duration-300 text-black"
					:class="{
						'text-gray-400': !cell.date,
						'cursor-pointer hover:bg-gray-100': cell.date,
						'bg-indigo-600 text-white font-bold':
							cell.date && isToday(cell.date),
						'ring-2 ring-indigo-500 scale-90':
							cell.date && isSelected(cell.date),
					}"
					@click="cell.date ? changeDay(cell.date) : null"
				>
					{{ cell.date }}
				</div>
			</div>

			<button
				@click="isModalCalendar = false"
				class="absolute top-3 right-3 p-1 text-gray-500 hover:text-gray-700 hover:bg-gray-100 rounded-full transition"
			>
				<X class="w-5 h-5" />
			</button>
		</div>
	</transition>
</template>
