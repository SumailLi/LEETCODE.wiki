### 146.LRU Cache


	class LRUCache extends LinkedHashMap<Integer,Integer>{
		private int capacity;
		public LRUCache(int capacity){
			super(capacity, 0.75F, true);
			this.capacity=capacity;
		}
		public int get(int key){
			return super.getOrDefault(key, -1);
		}
		public void put(int key, int value){
			super.put(key, value);
		}
		@Override
		protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest){
			return size()>capacity;
		}
	}
### 56.Merge Intervals


	class Solution{
		public int[][] merge(int[][]intervals){
			Arrays.sort(intervals, new Comparator<int []>{
				public int compare(int[] a, int[] b){
					return a[0]-b[0];
				}	
			}
			LinkedList<Int[]> merged=new LinkedList<>();
			for(int[] interval : intervals)
				if(merged.isEmpty() || merged.getLast()<interval[0]){
					merged.add(interval);
				}
				else
                                       merged.getLast[1]=Math.max(merged.getLast()[1], interval[1]);
			}		
                        return merged.toArray(new int[merged.size()][]);      
		} 
	}

### 42.Trapping Rain Water


         class Solution{
               public int trap(int[] height){
                    
         }

        }


