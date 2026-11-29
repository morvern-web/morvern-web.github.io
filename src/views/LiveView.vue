<template>
  <main class="live-container">
    <div
      v-for="(dateGroup, groupHeader) in groupedDates"
      :key="groupHeader"
      class="live-group"
    >
      <h2 class="live-group-header">
        {{ groupHeader }}
      </h2>

      <div
        v-if="!dateGroup[0]"
        class="live-group-empty live-date-entry"
      >
        <span>We have not announced any upcoming shows at this time. </span>
        <span>Check back often for updates.</span>
      </div>

      <div
        v-else
        v-for="group in dateGroup"
        :key="Object.keys(group)[0]"
        class="live-date-group"
      >
        <div
          v-for="(shows, dateHeader) in group"
          :key="dateHeader"
        >
          <h5 class="live-date-header">
            {{ dateHeader }}
          </h5>

          <MorvLive
            :entries="shows"
            :reverse="(groupHeader === labelFuture)"
          />
        </div>
      </div>
    </div>
  </main>
</template>

<script>
export default {
  name: 'LiveView',

  data() {
    return {
      groupedDates: {},
      labelFuture: 'Upcoming',
      labelPast: 'Previous',
    };
  },

  mounted() {
    setTimeout(() => {
      this.groupedDates = {
        [this.labelFuture]: [],
        [this.labelPast]: [],
      };
      const tmp = {};

      this.liveData.forEach((i) => {
        if (i.hidden) {
          return;
        }

        if (i.announced && this.$date(i.announced) > this.$date()) {
          return;
        }

        const date = this.$date(i.date);
        const past = date.add(1, 'day') < this.$date();

        if (i.cancelled && past) {
          return;
        }

        const group = past ? this.labelPast : this.labelFuture;
        const year = date.format('YYYY');

        if (!tmp[group]) {
          tmp[group] = {};
        }
        if (!tmp[group][year]) {
          tmp[group][year] = [];
        }
        tmp[group][year].push(i);
      });

      this.groupedDates[this.labelFuture] = [tmp[this.labelFuture]];

      const sortKeys = Object.keys(tmp[this.labelPast] || {});
      if (!sortKeys.length) {
        delete this.groupedDates[this.labelPast];
        return;
      }

      sortKeys.sort().reverse().forEach((i) => {
        this.groupedDates[this.labelPast]
          .push({ [i]: tmp[this.labelPast][i] });
        });
      },
    10);
  },
};
</script>

<style lang="less" scoped>
.live-container {
  .live-group {
    &:not(:last-child) {
      padding-bottom: 25px;
      border-bottom: 2px solid grey;
      margin-bottom: 40px;
    }

    .live-date-group {
      margin-bottom: 25px;
    }
  }
}

.live-group-empty {
  position: relative;
  background-color: fade(black, 50%);
  color: white;
  font-size: 1.1rem;
  padding: 10px 15px;
  border-top: 2px solid grey;
  border-bottom: 2px solid grey;
  display: flex;
  flex-wrap: wrap;
  :first-child {
    padding-right: 5px;
  }
}
</style>
