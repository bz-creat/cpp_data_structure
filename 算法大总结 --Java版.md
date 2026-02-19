# 算法大总结 --Java版

## 1、异或运算

 ### 异或运算性质

- 异或运算就是无进位相加
- 异或运算满足交换律、结合律，也就是同一批数字，不管异或顺序是什么，最终的结果都是一个
- $0\;xor\;n=n\;\;\;n\;xor\;n=0$

- 整体异或和结果是x，整体中某个部分的异或和如果是y，那么剩下部分的异或和是x^y

### Brian Kernighan算法

此算法用于提取出二进制中最右侧的1，得到的是一种状态，此位左右两侧都为0

算法原理：

1. $n -> \text{n取反}\; -> \text{n取反}+1$
2. $n \& (\text{n取反}+1)$

总结而言，就是$n\&(-n)$

### 向上取整

**(a/b)**结果向上取整，如果a和b都是**非负数**，可以写成**(a+b-1)/b**

### 防止溢出

1. ```java
   m = l + ((r-l)>>1);  //等价于 m = (l+r) / 2         
   ```

2. 

---

---

## 题解精粹

### 一、双指针

#### 1、FindTheDuplicateNumber

https://leetcode.cn/problems/find-the-duplicate-number/

本题的关键点在于识别出其中的成环（利用数值和下标），然后使用快慢指针

其中的规律非常重要，比如**相遇是什么情况，该做什么等等**

```java
public class FindTheDuplicateNumber {

    public static int findDuplicate(int[] nums){
        if(nums == null || nums.length < 2){
            return -1;
        }
        int slow = nums[0];
        int fast = nums[nums[0]];
        while(slow != fast){
            slow = nums[slow];
            fast = nums[nums[fast]];
        }
        //相遇了，快指针回到开头
        fast=0;
        while (slow != fast){
            fast = nums[fast];
            slow = nums[slow];
        }
        return slow;
    }
}
```

#### 2、SortArrayByPairtyII 

https://leetcode.cn/problems/sort-array-by-parity-ii/

此题是使用奇数放在奇数位置上，偶数放在偶数位置上，不断的交换，当有一方超过范围时代表已经完成

```java
public class SortArrayByPairtyII {

    public static int[] sortArrayByPairtyII(int[] nums){
        int n = nums.length;
        for(int odd=1,even=0;odd<n && even<n;){
            if((nums[n-1] & 1) ==1){
                swap(nums,odd,n-1);
                odd+=2;
            }else{
                swap(nums,even,n-1);
                even+=2;
            }
        }
        return nums;
    }

    public static void swap(int[] nums,int i,int j){
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }
}
```

#### 3、TrappingRainWater

https://leetcode.cn/problems/trapping-rain-water/

此题接雨水比较具有难度，但只要理解了内核，也很简单：

首先，想要计算某个位置的存水量就要考虑其左右区域的最大值，然后进行计算

其次，双指针的解法是脱胎于第一种解法，虽然想要找到某位置的存水量需要考虑左右区域的最大值，但当计算时，实际上只需要较小的最大值

```java
public class TrappingRainWater {

    /**
     * 使用辅助数组（第一种解法）
     * 时间复杂度为O(n) , 额外空间复杂度为O(n)
     */

    public static int trap(int[] height){
        int n = height.length;
        int[] lmax = new int[n];
        int[] rmax = new int[n];
        lmax[0] = height[0];
        //0~i上的最大值记录在lmax数组上
        for(int i=1;i<n;i++){
            lmax[i] = Math.max(lmax[i-1],height[i]);
        }
        rmax[n-1] = height[n-1];
        //i~n-1上的最大值记录在rmax数组上
        for(int i=n-2;i>=0;i--){
            rmax[i] = Math.max(rmax[i+1],height[i]);
        }
        int ans = 0;

        for(int i=1;i<n-1;i++){
            ans += Math.max(0,Math.min(lmax[i-1],rmax[i+1])-height[i]);
        }
        return ans;
    }

    /**
     * 双指针的解法（最优解）
     * 时间复杂度O(n),额外空间复杂度O(1）
     * 核心在于：判断某个位置的存水量，需要看此位置的左右区域的最大值，
     * 而实质上计算存水量，只需要较小的最大值，所以双指针的解法在寻找
     * 较小的最大值（因为一旦找到了较小的一方，较大一方的最大值也不会小于
     * 当前的最大值
     */

    public static int trap1(int[] height){
        int l = 1,r = height.length -2 , lmax = height[0] ,rmax = height[height.length-1];
        int ans = 0;
        while (l<=r){
            if(lmax<=rmax){
                ans += Math.max(0,lmax-height[l]);
                lmax = Math.max(lmax,height[l++]);
            }else{
                ans += Math.max(0,rmax-height[r]);
                rmax = Math.max(rmax,height[r--]);
            }
        }
        return ans;
    }
}
```

#### 4、BoatsToSavePeople

https://leetcode.cn/problems/boats-to-save-people/

```java
import java.util.Arrays;

public class BoatsToSavePeople {

    //时间复杂度为O(n * logn) , 因为有排序，额外的空间复杂度为O(1)
    public int numRescueBoats(int[] people,int limit){
        Arrays.sort(people);
        int ans = 0;
        int l = 0,r = people.length-1;
        int sum = 0;
        while(l<=r){
            sum = l==r ? people[r] : people[l]+people[r];
            if(sum > limit){
                r--;
            }else{
                l++;
                r--;
            }
            ans++;
        }
        return ans;
    }
}
```

#### 5、ContainerWithMostWater

https://leetcode.cn/problems/container-with-most-water/

此题需要明白

```java
if(height[l]<=height[r]){
                l++;
   }else{
                r--;
   }
```

这里的原因

```java
public class ContainerWithMostWater {
    public int maxArea(int[] height){
        int ans = 0;
        for(int l=0,r=height.length-1;l<r;){
            ans = Math.max(ans,Math.min(height[l],height[r])*(r-l));
            if(height[l]<=height[r]){
                l++;
            }else{
                r--;
            }
        }
        return ans;
    }
}
```

#### 6、Heaters

https://leetcode.cn/problems/heaters/

此题是考虑距离的问题，寻找出最适合每个房屋的供暖器，然后计算最小的最大值

```java
import java.util.Arrays;

public class Heaters {

    public static int findRadius(int[] houses,int[] heaters){
        Arrays.sort(houses);
        Arrays.sort(heaters);
        int ans = 0;
        for(int i=0,j=0;i<houses.length;i++){
            //i号房屋
            //j号供暖器
            while (!best(houses,heaters,i,j)){
                j++;
            }
            ans = Math.max(ans,Math.abs(heaters[j] - houses[i]));
        }
        return ans;
    }

    public static boolean best(int[] houses,int[] heater,int i,int j){
        return j==heater.length - 1
                ||
                Math.abs(heater[j]-houses[i]) < Math.abs(heater[j+1]-houses[i]);
    }
}
```

#### 7、FirstMissingPositive

https://leetcode.cn/problems/first-missing-positive/

此题是很多难题的原型，可以多加研究，其中的垃圾区与交换都是很优质的思想

```java
public class FirstMissingPositive {

    public static int firstMissingPositive(int[] arr){
        //l的左边，都是做到i位置上放着i+1的区域
        //永远盯着l位置的数字看，看能不能扩充到(l++)
        int l = 0;
        //[r...]垃圾区
        //最好的状况下，认为l~r是可以收集全的，每个数字收集1个，不能有垃圾
        //如果有垃圾，预期就会变差（r--）
        int r = arr.length;
        while(l<r){
            if(arr[l]==l+1){
                l++;
            }else if(arr[l]<=l || arr[l]>r || arr[arr[l]-1]==arr[l]){
                swap(arr,l,--r);
            }else{
                swap(arr,l,arr[l]-1);
            }
        }
        return l+1;
    }

    public static void swap(int[] arr,int i,int j){
        int tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }
}
```

---

### 二、二分

#### 1、kokoEatingBananas

https://leetcode.cn/problems/koko-eating-bananas/

本题采用二分法，首先确定范围，然后不断的二分，最终找到答案

确定范围的阶段可以留意一下

```java
public class kokoEatingBananas {

    public static int minEatingSpeed(int[] piles,int h){

        int l = 1;
        int r =0;
        for(int pile : piles){
            r = Math.max(r,pile);
        }

        //不停的二分
        int ans = 0;
        int m = 0;
        while(l<=r){
            //等价于 m = (l+r) / 2
            m = l + ((r-l)>>1);
            if(f(piles,m)<=h){
                //达标
                //记录答案，去左侧二分
                ans = m;
                r = m-1;
            }else{
                l = m+1;
            }
        }
        return ans;
    }

    public static long f(int[] piles,int speed){
        long ans = 0;
        for(int pile : piles){
            //(a/b)结果向上取整，如果a和b都是非负数，可以写成(a+b-1)/b
            ans += (pile+speed-1) / speed;
        }
        return ans;
    }
}
```

#### 2、
