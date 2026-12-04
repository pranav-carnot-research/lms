<template>
	<div v-if="batch?.data" class="">
		<div class="w-full flex items-center justify-between pb-4">
			<div class="font-medium text-ink-gray-7">
				{{ __('Statistics') }}
			</div>
		</div>
		<div class="grid grid-cols-2 md:grid-cols-4 gap-5 mb-8">
			<div class="border rounded-md p-4 flex flex-col gap-1">
				<div class="text-2xl font-semibold text-ink-gray-9">{{ studentCount.data || 0 }}</div>
				<div class="text-sm text-ink-gray-6">{{ __('Students') }}</div>
			</div>
			<div class="border rounded-md p-4 flex flex-col gap-1">
				<div class="text-2xl font-semibold text-ink-gray-9">{{ certificationCount.data || 0 }}</div>
				<div class="text-sm text-ink-gray-6">{{ __('Certified') }}</div>
			</div>
			<div class="border rounded-md p-4 flex flex-col gap-1">
				<div class="text-2xl font-semibold text-ink-gray-9">{{ batch?.data?.courses?.length || 0 }}</div>
				<div class="text-sm text-ink-gray-6">{{ __('Courses') }}</div>
			</div>
			<div class="border rounded-md p-4 flex flex-col gap-1">
				<div class="text-2xl font-semibold text-ink-gray-9">{{ assessmentCount.data || 0 }}</div>
				<div class="text-sm text-ink-gray-6">{{ __('Assessments') }}</div>
			</div>
		</div>

		<div v-if="showProgressChart" class="border rounded-md p-4">
			<div class="font-medium text-ink-gray-7 mb-1">{{ __('Batch Summary') }}</div>
			<div class="text-sm text-ink-gray-5 mb-4">{{ __('Progress of students in courses and assessments') }}</div>
			<ApexChart
				type="bar"
				height="300"
				:options="barOptions"
				:series="barSeries"
			/>
		</div>
	</div>
</template>
<script setup lang="ts">
import { createResource } from 'frappe-ui'
import { computed } from 'vue'
import ApexChart from 'vue3-apexcharts'

const props = defineProps<{
	batch: { [key: string]: any } | null
}>()

const studentCount = createResource({
	url: 'frappe.client.get_count',
	cache: ['batch_student_count', props.batch?.data?.name],
	params: {
		doctype: 'LMS Batch Enrollment',
		filters: { batch: props.batch?.data?.name },
	},
	auto: true,
})

const assessmentCount = createResource({
	url: 'lms.lms.utils.get_batch_assessment_count',
	cache: ['batch_assessment_count', props.batch?.data?.name],
	params: {
		batch: props.batch?.data?.name,
	},
	auto: true,
})

const chartData = createResource({
	url: 'lms.lms.utils.get_batch_chart_data',
	cache: ['batch_chart_data', props.batch?.data?.name],
	params: { batch: props.batch?.data?.name },
	auto: true,
})

const certificationCount = createResource({
	url: 'frappe.client.get_count',
	cache: ['batch_certificate_count', props.batch?.data?.name],
	params: {
		doctype: 'LMS Certificate',
		filters: { batch_name: props.batch?.data?.name },
	},
	auto: true,
})

const filteredChartData = computed(() =>
	(chartData.data || []).filter((item: { value: number }) => item.value > 0)
)

const showProgressChart = computed(
	() =>
		studentCount.data &&
		(props.batch?.data?.courses?.length || assessmentCount.data)
)

const barOptions = computed(() => ({
	chart: {
		type: 'bar',
		toolbar: { show: false },
	},
	plotOptions: {
		bar: {
			horizontal: true,
			borderRadius: 4,
		},
	},
	dataLabels: { enabled: false },
	xaxis: {
		categories: filteredChartData.value.map((item: { task: string }) => item.task),
		title: { text: __('Number of Students') },
		min: 0,
		tickAmount: 1,
	},
	yaxis: {
		title: { text: __('Tasks') },
	},
	grid: {
		borderColor: '#e5e7eb',
	},
	colors: ['#4f46e5'],
	tooltip: {
		y: { title: { formatter: () => __('Students') + ': ' } },
	},
}))

const barSeries = computed(() => [
	{
		name: __('Students'),
		data: filteredChartData.value.map((item: { value: number }) => item.value),
	},
])
</script>
